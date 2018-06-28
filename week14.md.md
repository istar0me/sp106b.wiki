# Makefile
## 03-make
```makefile
CC := gcc
CFLAGS = -O0
TARGET = run.o
all: $(TARGET)

## 等同於 gcc -O0 sum.c main.c -o run.o
$(TARGET): sum.c main.c
	$(CC) $(CFLAGS) $^ -o $@ 

clean:
	rm -f *.o
```
* 如果只打 `make` 會執行第一個目標（all），如果需要指定特定區塊需加上特定名稱（如 `make clean`）

### 參數
* `$@` : 該規則的目標文件 (Target file)
* `$^` : 依賴文件列表中的所有依賴文件
* `$<` : 依賴文件列表中的第一個依賴文件 (Dependencies file)

### 結果
```bash
minidino-macbook:03-make minidino$ make
gcc -O0 sum.c main.c -o run.o
```

## 04-makeLib
```makefile
CC := gcc
AR := ar
CFLAGS = -O0
TARGET = run.o
LIB = libstat.a

all: $(TARGET)

$(TARGET): $(LIB) main.o
	$(CC) $(CFLAGS) $^ -L ./ -lstat -o $@

$(LIB): sum.o
	$(AR) -r $@ $^

%.o: %.c
	$(CC) -c $< -o $@

clean:
	rm -f *.o
```

### 結果
```bash
minidino-macbook:04-makeLib minidino$ make
gcc -c sum.c -o sum.o ## 將 sum.c 編譯成 sum.o（但不連結）
ar -r libstat.a sum.o ## 將 sum.o 包裝成名為 libstat.a 的函式庫
gcc -c main.c -o main.o ## 將 main.c 編譯成 main.o（但不連結）
gcc -O0 main.o -L ./ -lstat -o run.o ## 
```
* `-c` : 只編譯(compile)，不連結(link)
* `ar -r` : 製作靜態函式庫，將目的檔包裝成函式庫
    * `ar` : archive
    * `-r` : 壓縮(reduce?)
* `.a` : 函式庫的副檔名
    * 基本上函式庫的名稱要叫做 `libxxx.a`
* `-O0` : 第 0 等級的最佳化（沒有最佳化）
    * O : Optimize
    * `-O3` : 第 3 三級的最佳化（最多最佳化）
    * 雖然 `-O0` 沒有最佳化，但方便轉換成組合語言，通常開發階段會選擇 `-O0`；而 `-O3` 則適合用在出貨階段，增加執行效率
* `-L ./` : 指定要連結的資料夾為 `./`
* `-lstat` : 等同於 `libstat.a`