---
title: "i-node와 open/read 처리 과정"
date: "2026-12-18"
category: "File Structure"
tags:
  - FS
summary: "디스크 포맷팅과 i-node 구조, open/read 호출이 처리되는 과정 정리"
draft: false
---
# 개요

`fd = open("/usr/lik/data.txt", O_RDONLY, 0);` 한 줄을 쓰면 OS는 디스크 어디에서 이 파일을 찾아낼까?  
디스크는 block으로 나뉘어 있을 뿐, 파일 이름 같은 건 모른다.  
이번 글에서는 디스크 포맷팅과 i-node 구조, 그리고 open/read가 처리되는 과정에 대해 정리해보려 한다.

---

# 파일 시스템과 Disk Formatting

### 1. 계층 구조

- 응용 프로그램은 디스크에 직접 접근하지 않고 여러 계층을 거친다.

```text
Application Program
        ↕
DBMS (or File System)
        ↕
Operating System - Buffer
        ↕
Secondary Memory Device
```

### 2. Disk Formatting

- 디스크의 물리 주소는 (Cylinder#, Track#, Sector#) 형태다.
- 위 계층에서는 이걸 Block 0 ~ Block n 같은 번호로만 본다.
- 이 logical address(Block#)와 physical address의 mapping을 정하는 것이 Disk Formatting이다.

---

# i-node

### 1. i-node란

![i-node의 Attributes와 Pointers to data block](../../../public/images/inode_and_file_open_read/inode_structure.png)

- i는 index의 i다. 이름 그대로 파일 하나에 대한 색인이다.
- 크게 두 부분으로 나뉜다.
  - Attributes: type(directory, data, special), permission, ownership, 생성/수정 시각
  - Pointers to data block: 실제 내용이 있는 data block의 위치
- 디렉토리도 data block에 저장되는 파일의 한 종류다.

책 뒤의 색인처럼 내용은 따로 두고 어디 있는지만 적어 둔 카드라고 생각하면 편하다.

### 2. Data block을 가리키는 pointer

![i-node의 pointer가 data block과 pointer block을 가리키는 구조](../../../public/images/inode_and_file_open_read/inode_pointer.png)

```text
i-node
 ├─ Attributes
 ├─ Pointer 0~9 ──────→ Data Block × 10
 ├─ Single indirect ──→ Pointer Block(1024개) → Data Block
 └─ Double indirect ──→ Pointer Block → Pointer Block → Data Block
```

- 앞의 10개 pointer는 data block을 직접 가리킨다.
- 더 큰 파일은 pointer block을 거친다. pointer block 하나에 block 주소 1024개가 들어간다.
- 슬라이드엔 direct Pointer라고 적혀 있지만 보통 indirect라고 부른다고 한다.. 

슬라이드 숫자대로면 block 하나가 4KB인 셈이라 대략 이렇게 계산된다.


| pointer         | 가리킬 수 있는 크기             |
| --------------- | ----------------------- |
| direct 10개      | 10 × 4KB = 40KB         |
| single indirect | 1024 × 4KB = 4MB        |
| double indirect | 1024 × 1024 × 4KB = 4GB |


### 3. MINIX의 inode 구조체

```c
EXTERN struct inode {
  unshort i_mode;               /* 파일 종류, 접근 권한 등 */
  uid i_uid;                    /* 파일 소유자의 user id */
  file_pos i_size;              /* 현재 파일 크기 (byte) */
  real_time i_modtime;          /* 파일 데이터를 마지막으로 수정한 시각 */
  gid i_gid;                    /* group 번호 */
  links i_nlinks;               /* 이 파일을 가리키는 link 수 */
  zone_nr i_zone[NR_ZONE_NUMS]; /* direct, single/double indirect zone 번호 */

  /* 아래 항목은 디스크에는 없다. */
  dev_nr i_dev;                 /* 이 inode가 있는 device */
  inode_nr i_num;               /* 해당 (minor) device에서의 inode 번호 */
  short int i_count;            /* inode 사용 횟수, 0이면 빈 slot */
  char i_dirt;                  /* CLEAN 또는 DIRTY */
  char i_pipe;                  /* pipe면 I_PIPE로 설정 */
  char i_mount;                 /* 이 파일 위에 mount되어 있으면 설정 */
  char i_seek;                  /* LSEEK 때 설정, READ/WRITE 때 해제 */
} inode[NR_INODES];
```

- `i_zone` 배열이 위의 pointer들이다.
- 파일 이름 필드는 없다. 이름은 뒤에서 볼 directory block에 들어 있다.

### 4. Block 배치

![Boot/Super block, i-node 영역, data block으로 나뉜 디스크 block 배치](../../../public/images/inode_and_file_open_read/block_configuration.png)

- 포맷할 때 i-node 영역이 정해지고, 나머지가 user space다.

---

# open()과 read()의 처리 과정

### 1. 경로 따라가기

directory block에는 (i-node 번호, 이름) 쌍이 들어 있다.

```text
i-node 1   (/)        → root block     : 6 usr
i-node 6   (/usr)     → /usr block     : 19 lik
i-node 19  (/usr/lik) → /usr/lik block : 107 data.txt
i-node 107 (data.txt) → data block
```

- directory block에는 자신(`.`)과 부모(`..`)의 i-node 번호도 있다.
- 결국 경로 탐색은 i-node → directory block → i-node의 반복이다.

### 2. open

1. 루트나 현재 디렉토리부터 따라가 `data.txt`의 i-node를 찾는다.
2. 소유자와 접근 권한을 확인한다.
3. OpenFileTable에 등록하고 offset, mode 같은 값을 초기화한다. fd는 이 테이블의 배열 index다.

### 3. read

4. 소유권과 권한을 확인한다.
5. `OpenFileTable[fd].filep` 위치부터 100 bytes를 buf로 읽고, `filep += 100` 한다.

### 4. Open File Descriptor Array

- 프로세스마다 open file descriptor 테이블을 하나씩 가진다. (MINIX의 `fp_filp[NR_FDS]`)
- 각 entry가 가리키는 `filp`에는 mode, i-node pointer, 현재 위치(`filp_pos`) 등이 있다.


| fd  | 용도     |
| --- | ------ |
| 0   | stdin  |
| 1   | stdout |
| 2   | stderr |


### 5. read.c의 핵심 루프

```c
while (nbytes != 0) {
    off = position % BLOCK_SIZE;
    chunk = MIN(nbytes, BLOCK_SIZE - off);
    r = rw_chunk(rip, position, off, chunk, ...);
    nbytes -= chunk;
    position += chunk;
}
```

- 요청한 byte 수를 block 경계에 맞춰 chunk로 잘라 읽는다.
- 위의 `filep += 100`이 코드에서는 `position += chunk`로 나타난다.

---

# 마치며

파일 이름은 directory block에, 파일 정보와 data block 위치는 i-node에 있다.  
open은 경로를 따라 i-node를 찾아 OpenFileTable에 등록하고, read는 그 entry의 위치부터 읽어 온다.  

fd가 결국 배열의 index일 뿐이라는 게 생각보다 단순해서 기억에 남는다.  
다음에는 같은 자료 뒤쪽의 fixed/variable size record와 slotted page를 정리해볼 것 같다.