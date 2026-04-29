# 🚀 3DGS-Viewer 시작하기 (Getting Started)

이 문서는 소형 제품 3D 스캔 및 360° 가상 시점 뷰어 프로젝트의 로컬 개발 환경 설정 가이드입니다.

## 1. 필수 설치 프로그램
- **Python 3.10 이상**
- **C++ 컴파일러 & CUDA Toolkit:** 3DGS 렌더링 최적화를 위해 필수입니다.
- **Colmap:** 카메라 포즈(SfM) 추정용

## 2. 프로젝트 실행 방법
```bash
# 가상환경 생성 및 접속
python -m venv venv
source venv/Scripts/activate # 윈도우 기준

# 패키지 설치
pip install -r requirements.txt