# 🎯 YouTube 채널 종합 분석 대시보드

YouTube 채널의 성장을 분석하고 1백만 구독자 달성을 위한 종합 분석 시스템입니다.

## ✨ 주요 기능

### 📊 채널 분석
- **채널 기본 정보**: 구독자 수, 총 조회수, 영상 수, 채널 생성일
- **성장률 분석**: 1백만 구독자까지 예상 일수 계산
- **참여도 분석**: 평균 참여율, 인기 업로드 요일 분석
- **영상 통계**: 평균 영상 길이, 일간 평균 조회수

### 🎬 영상 데이터 수집
- **인기 영상 TOP 10**: 조회수 기준 인기 영상 분석
- **전체 영상 목록**: 최대 100개 영상 상세 정보 수집
- **자막/스크립트 수집**: Apify API 연동으로 자막 데이터 수집
- **참여도 계산**: 좋아요, 댓글 기반 참여율 분석

### 📈 데이터 내보내기
- **CSV 내보내기**: 채널 목록, 영상 데이터, 실행 로그
- **종합 분석 보고서**: Markdown 형식의 상세 분석 보고서
- **데이터 미리보기**: 내보내기 전 데이터 확인 기능

### 🔧 API 연동
- **YouTube Data API v3**: 채널 및 영상 정보 수집
- **Apify API**: 자막/스크립트 수집 (선택사항)
- **실시간 데이터**: 최신 채널 정보 자동 업데이트

## 🚀 시작하기

### 1. API 키 설정
1. [Google Cloud Console](https://console.cloud.google.com/)에서 YouTube Data API v3 키 발급
2. (선택사항) [Apify](https://apify.com/)에서 API 키 발급 (자막 수집용)

### 2. 실행 방법
```bash
# 저장소 클론
git clone https://github.com/Lrinvl1203/channel_analyzer.git
cd channel_analyzer

# 로컬 서버 실행
python -m http.server 8000
# 또는
npm start
```

3. 브라우저에서 `http://localhost:8000` 접속

### 3. 사용법
1. **API 키 입력**: YouTube Data API 키 입력 및 저장
2. **채널 추가**: 분석할 YouTube 채널 URL 추가
3. **데이터 수집**: 채널 정보 및 영상 데이터 자동 수집
4. **분석 확인**: 대시보드에서 실시간 분석 결과 확인
5. **데이터 내보내기**: CSV 또는 보고서 형태로 데이터 다운로드

## 📋 지원하는 채널 URL 형식

- `https://www.youtube.com/@channelname`
- `https://www.youtube.com/channel/UCxxxxx`
- `https://www.youtube.com/c/customname`
- `https://www.youtube.com/user/username`

## 🛠️ 기술 스택

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Charts**: Chart.js
- **HTTP Client**: Axios
- **APIs**: YouTube Data API v3, Apify API
- **Storage**: LocalStorage (브라우저)

## 📊 분석 항목

### 채널 분석
- 구독자 수 및 성장률
- 총 조회수 및 평균 조회수
- 영상 업로드 빈도
- 채널 생성일부터 경과 시간
- 1백만 구독자까지 예상 일수

### 영상 분석
- 조회수, 좋아요, 댓글 수
- 참여율 (Engagement Rate)
- 일간 평균 조회수
- 영상 길이 및 업로드 시간
- 태그 및 설명 분석
- 자막/스크립트 내용 (선택사항)

## 🔒 개인정보 보호

- 모든 데이터는 브라우저 로컬 스토리지에 저장
- API 키는 로컬에만 저장되며 외부로 전송되지 않음
- 수집된 데이터는 사용자의 브라우저에서만 처리

## 📝 라이선스

MIT License - 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 문의

- GitHub Issues: [Issues](https://github.com/Lrinvl1203/channel_analyzer/issues)
- 이메일: [GitHub 프로필](https://github.com/Lrinvl1203)을 통해 연락

## 🙏 감사의 말

- YouTube Data API v3
- Apify API
- Chart.js
- 모든 오픈소스 라이브러리들

---

**⭐ 이 프로젝트가 도움이 되었다면 Star를 눌러주세요!**
