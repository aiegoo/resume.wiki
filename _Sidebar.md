Day 1

## 수업 흐름

1. 파이썬 기초 문법
2. 파이썬 데이터분석 패키지
3. 머신러닝
4. 딥러닝
5. Django 웹 서비스 project

## 원격툴

<https://remotedesktop.google.com/support>

## [04] cx_freeze로 EXE 만들기

### 1. <http://cx-freeze.sourceforge.net>
### 2. install

  ```bash
  pip install cx_freeze
  ```

### 3. script 생성

  ```python
  # /reexam/Setup.py
  # -*- coding: utf-8 -*-
  import sys
  from cx_Freeze import setup, Executable

  setup(name = "Pyperclip",
        version = "1.0",
        description = "Pyperclip phone email filter",
        author = "dev",
        executables = [Executable("re09.py")])
        # executables = [Executable("re09.py", base="Win32GUI")])
  ```

### 4. 실행

  ```bash
  setup.py build
  build/exe.win-amd64-3.6/re09.exe
  ```
  
  실행
