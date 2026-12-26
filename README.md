# Disc Image Studio 비공식 한국어판 💿

**한국어** | [English](README.en.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Türkçe](README.tr.md) | [Čeština](README.cs.md) | [Português (Brasil)](README.pt-BR.md)

CD, DVD, 블루레이 디스크에 **눈에 보이는 그림**을 새기는 윈도우 앱 [Disc Image Studio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio)를 한국어로 바꾼 버전이에요.

> [!IMPORTANT]
> 원래 앱을 만든 사람들과 관계없는 **비공식** 버전이에요. 한국어판에서 생긴 문제는 원래 저장소가 아니라 이 저장소의 Issues에 적어 주세요.

![한국어 첫 화면](docs/images/ko/home.png)

![한국어 디자인 화면](docs/images/ko/design.png)

![한국어 미리보기 화면](docs/images/ko/preview.png)

## 켜는 방법

1. 이 저장소의 **Releases**에서 zip 파일을 받아 압축을 풀어요.
2. `DiscImageStudio-한국어판3.exe`를 더블클릭해요. 설치는 필요 없어요.
3. 한국어가 아니면 톱니바퀴, 언어, **한국어**를 고르고 저장해요.

64비트 윈도우 10(2004 이상)이나 윈도우 11에서 쓸 수 있어요.

파일에 회사 서명이 없어서 윈도우가 "인식할 수 없는 앱"이라고 알릴 수 있어요. 믿을 수 있는 곳에서 받은 파일인지 확인한 뒤에 실행하세요.

## 굽기 전에 꼭 읽어 주세요 🔥

- 앱의 "바로 굽기"는 원래 앱에서도 **실험 기능**이에요. 버려도 되는 디스크로 먼저 해 보세요.
- 한 번만 쓸 수 있는 디스크(CD-R, DVD-R, BD-R)는 구우면 되돌릴 수 없어요.
- 다시 쓸 수 있는 디스크도 지우거나 덮어쓰면 안에 있던 파일이 사라져요.
- 한국어판 3으로 진짜 디스크를 굽는 시험은 아직 하지 않았어요. 가짜 드라이브로만 시험했어요.

## 원래 앱과 다른 점

- 화면 글자 1,327개와 굽기 안내 307개를 한국어로 옮겼어요. 번역과 코드 수정은 AI의 도움을 받았어요.
- 한글이 잘 보이도록 [Pretendard](https://github.com/orioncactus/pretendard) 글꼴을 넣었어요.
- 앱 안의 업데이트를 껐어요. 공식 버전으로 바뀌면 한국어가 사라지기 때문이에요.
- 굽기 전에 섹터 수가 다르거나, 빠른 속도를 골랐거나, 배터리로 켜져 있으면 알려 줘요(한국어판 3). 못 쓰는 디스크도 쉬운 말로 알려 줘요.
- 굽기 화면이 드라이브를 못 찾을 때가 있던 문제를 고쳤어요(한국어판 2). 왼쪽 드라이브 카드와 굽기 화면이 동시에 드라이브를 찾으면 생기던 문제라서, 이제 한 번에 하나씩만 찾아요.
- 디스크에 쓰는 데이터는 바꾸지 않았어요.
- 원래 저장소의 자동 배포 설정(`.github/workflows`)은 뺐어요.

Disc Image Studio v1.8.0을 바탕으로 2026-12-26에 고친 한국어판 3이에요. 자세한 내용은 [KOREAN-EDITION.md](KOREAN-EDITION.md)에 있어요.

## 직접 만들기

[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)를 설치하고 이 폴더에서 실행해요.

```powershell
dotnet publish src/DiscImageStudio.App/DiscImageStudio.App.csproj -c Release -r win-x64 --self-contained true -p:Version=1.8.0 -p:AssemblyVersion=1.8.0.0 -p:FileVersion=1.8.0.0 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true
```

## 라이선스

원래 앱과 같은 [GPL-3.0-or-later](LICENSE)예요. 누구나 쓰고, 고치고, 나눌 수 있어요. 대신 고친 것을 나눌 때는 같은 라이선스를 쓰고, 고친 사실을 적고, 소스도 함께 공개해야 해요. 보증은 없어요.

- 원래 앱: Copyright (c) 2026 Disc Image Studio contributors
- CD 부분의 일부: Copyright (C) 2008-2022 arduinocelentano ([CDImage](https://github.com/arduinocelentano/cdimage))
- 글꼴과 다른 구성 요소: [LICENSE-NOTICE.md](LICENSE-NOTICE.md), [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)

멋진 앱을 만들고 공개해 준 원래 개발자들에게 고마워요! 💙
