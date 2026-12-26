# Disc Image Studio 비공식 한국어판 3 (2026-12-26)

이 폴더는 [Disc Image Studio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio) v1.8.0
(커밋 f3cb750fa13a34bb6e1a5ef20fb363593abcba76)을 고친 소스예요. 원래 만든 사람들과는 관계없는 비공식판이에요.
라이선스는 원래와 같은 GPL-3.0-or-later이고, 자세한 내용은 LICENSE와 LICENSE-NOTICE.md에 있어요.

바뀐 점:

- 언어 메뉴와 모든 글자 목록에 한국어를 넣었어요.
- 굽기, 드라이브, 이미지 만들기 부분의 중국어/영어 안내를 한국어로 보여 줘요
  (`Localization/EngineText.cs`, `Localization/Catalogs/KoreanEdition.json`).
- 한글이 잘 보이도록 Pretendard 글꼴(SIL OFL 1.1)을 넣었어요.
- 공식 업데이트를 받으면 한국어가 사라지므로 앱 안 업데이트를 껐어요.
- 굽기 화면이 드라이브를 못 찾을 때가 있던 문제를 고쳤어요. 왼쪽 드라이브 카드와 굽기 화면이 동시에
  드라이브를 찾으면 한쪽의 연결이 끊겼어요. 이제 드라이브 작업을 한 번에 하나씩만 해요
  (`src/DiscImageStudio.Burning/ImapiCom.cs`). 원래 앱 v1.8.0에도 있는 문제예요.
- 굽기 전에 실수를 알려 줘요(한국어판 3). 막지는 않고, 어떻게 할지는 직접 골라요
  (`ViewModels/BurnGuardViewModel.cs`, `Services/BurnAdvice.cs`, `Services/PowerSource.cs`,
  `Localization/Catalogs/KoreanEditionGuards.json`).
  - 넣은 디스크와 프로젝트의 섹터 수가 다르면 알려 주고, 버튼 하나로 디스크 값에 맞춰요.
  - 빠른 속도, 배터리 사용, 디스크에 맞춰 재지 않은 표준 프리셋, 흔들리는 곳을 굽기 직전에 알려 줘요.
  - 이미 쓴 디스크, 굽다가 실패한 디스크, 종류가 다른 디스크를 쉬운 말로 알려 줘요.
  - 보정 화면에서 읽은 값은 보정에만 들어간다고 알려 줘요.
- 드라이브가 디스크 ID(MID)를 안 주면 다른 길이로 한 번 더 물어보고, 그래도 안 되면 못 읽었다고 보여 줘요(한국어판 3).
- 디스크에 쓰는 데이터는 바꾸지 않았어요.

버전:

- 한국어판 1 (2026-12-25): 한국어를 넣었어요.
- 한국어판 2 (2026-12-25): 굽기 화면이 드라이브를 못 찾던 문제를 고쳤어요.
- 한국어판 3 (2026-12-26): 굽기 전에 실수를 알려 줘요.

만드는 방법 (.NET 10 SDK):

    dotnet publish src/DiscImageStudio.App/DiscImageStudio.App.csproj -c Release -r win-x64 --self-contained true -p:Version=1.8.0 -p:AssemblyVersion=1.8.0.0 -p:FileVersion=1.8.0.0 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:EnableWindowsTargeting=true
