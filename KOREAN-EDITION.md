# Disc Image Studio 비공식 한국어판 (2026-12-25)

이 폴더는 [Disc Image Studio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio) v1.8.0
(커밋 f3cb750fa13a34bb6e1a5ef20fb363593abcba76)을 고친 소스예요. 원래 만든 사람들과는 관계없는 비공식판이에요.
라이선스는 원래와 같은 GPL-3.0-or-later이고, 자세한 내용은 LICENSE와 LICENSE-NOTICE.md에 있어요.

바뀐 점:

- 언어 메뉴와 모든 글자 목록에 한국어를 넣었어요.
- 굽기, 드라이브, 이미지 만들기 부분의 중국어/영어 안내를 한국어로 보여 줘요
  (`Localization/EngineText.cs`, `Localization/Catalogs/KoreanEdition.json`).
- 한글이 잘 보이도록 Pretendard 글꼴(SIL OFL 1.1)을 넣었어요.
- 공식 업데이트를 받으면 한국어가 사라지므로 앱 안 업데이트를 껐어요.
- 원래 저장소의 자동 배포 설정(`.github/workflows`)을 빼고, 원래 README.md는 README.zh-CN.md로 옮겼어요.
- 디스크에 쓰는 데이터와 굽는 방법은 바꾸지 않았어요.

만드는 방법 (.NET 10 SDK):

    dotnet publish src/DiscImageStudio.App/DiscImageStudio.App.csproj -c Release -r win-x64 --self-contained true -p:Version=1.8.0 -p:AssemblyVersion=1.8.0.0 -p:FileVersion=1.8.0.0 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:EnableWindowsTargeting=true
