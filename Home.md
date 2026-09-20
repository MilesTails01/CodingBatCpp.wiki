# CodingBat C++

[CodingBat](https://codingbat.com/) is a great website for learning Java and Python. CodingBat itself is not supporting C++ unfortunately. This repository converted the CodingBat Examples into C++ as a local version. Have fun!

```
git clone https://github.com/MilesTails01/CodingBatCpp.git
```

## Overview

just open PROGRESS.md in VSCode you can press `Ctrl + Shift + V`. If you using installing [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) you can toggle the checkboxes after you. Click on the links if to open the `.cpp` file.

![](https://private-user-images.githubusercontent.com/83541965/655327041-daf8ba17-204a-4697-b8b6-739790c1e662.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODk4ODk3NTcsIm5iZiI6MTc4OTg4OTQ1NywicGF0aCI6Ii84MzU0MTk2NS82NTUzMjcwNDEtZGFmOGJhMTctMjA0YS00Njk3LWI4YjYtNzM5NzkwYzFlNjYyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA5MjAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwOTIwVDA3MzA1N1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTg0MGU5NmRmNzQ2Y2NlYjczMmU1MzMwZTQxNjZmNmU4Y2EwYWVlNGI5OTFlZTk3NzJhOTFhOTBlN2Q2OTgyZjgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.lcI0P2eu-Xrg1p19-diOU6V4yaD9ZnV4eBZJ_Z24pV8)


## Example

Lets open [./Warmup-1_intMax.cpp](./Warmup-1_intMax.cpp) for example. First read the task. 

> Given three int values, a b c, return the largest.

Fill in your solution into the prepared function and save.

```cpp
int intMax(int a, int b, int c)
{
	return max(max(a,b),c);
}
```

All you need to do is to copy the command underneath the task description and paste it into the terminal.

```bash
g++ -std=c++17 Warmup-1_intMax.cpp -o intMax && ./intMax
```

![](https://private-user-images.githubusercontent.com/83541965/655329000-fb5b865a-3816-44f7-9083-d4664bca1045.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODk4OTA1MDYsIm5iZiI6MTc4OTg5MDIwNiwicGF0aCI6Ii84MzU0MTk2NS82NTUzMjkwMDAtZmI1Yjg2NWEtMzgxNi00NGY3LTkwODMtZDQ2NjRiY2ExMDQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjA5MjAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwOTIwVDA3NDMyNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZlYTE0MjlkNmY1MzlkMTk1ZGZlNjlmZGY4ZDAzODFmMjlmYzIxZjkwNTBhOGY4ODVmMTRhYTNhMzgzYzJkMDUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT1pbWFnZSUyRnBuZyJ9.bEn1aEYe0_2J5i_RwvVFZSOKylDgN6KyuCXdSmT-Ecs)
