# meetRadar

딥러닝 모델이나 계정 없이, 주파수 도메인 신호처리(VAD + MFCC/피치 특징 + 군집화)만으로
회의 녹음의 화자를 분리해서 누가 가장 말을 많이/적게, 크게/작게, 빠르게/느리게,
고음/저음으로 말했는지 찾아주는 macOS 앱입니다.

## 설치

```bash
brew install --cask bemoregt/tap/meetradar
```

(Apple Silicon Mac 전용 빌드입니다.)

## 실행

```bash
open -a meetRadar
```

계정이나 토큰, 모델 다운로드가 전혀 필요 없습니다 — 설치하자마자 완전 오프라인으로
바로 사용할 수 있습니다.

## 랜딩 페이지

https://bemoregt.github.io/meetradar/

## 자매 앱

더 정확한 화자 분리가 필요하면 신경망(pyannote.audio) 기반의
[TalkRadar](https://github.com/bemoregt/talkradar)도 있습니다 (단, 계정/토큰과
수 GB 설치 용량이 필요합니다).

## License

MIT
