# CryptoAI Services

크립토 결제 기반 AI 서비스 플랫폼

## 파일 구조
```
ai-service/
├── index.html      # 메인 랜딩 페이지
├── RESEARCH.md     # 리서치 및 기획 문서
└── README.md       # 이 파일
```

## 배포 전 필요 작업

### 1. Form 연동 설정
현재 폼은 Formspree placeholder 사용 중. 두 가지 옵션:

**Option A: Formspree (추천)**
1. https://formspree.io 가입
2. 새 폼 생성
3. `index.html`의 `YOUR_FORM_ID`를 실제 ID로 교체

**Option B: Telegram Bot Webhook**
1. 별도 서버 필요 또는 Cloudflare Workers 사용
2. 폼 제출 → Telegram으로 직접 전송

### 2. 도메인 (선택)
- 무료: `username.github.io` 또는 `project.vercel.app`
- 유료: 원하는 도메인 구매 (Namecheap, Cloudflare 등)

## 배포 방법

### GitHub Pages (무료)
```bash
# 1. GitHub repo 생성
# 2. 코드 push
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main

# 3. Settings > Pages > Source: main branch
```

### Vercel (무료)
```bash
# 1. vercel.com 가입 (GitHub 연동)
# 2. Import project
# 3. 자동 배포
```

### Netlify (무료)
```bash
# 1. netlify.com 가입
# 2. 폴더 드래그 앤 드롭 또는 GitHub 연동
```

## 운영 흐름

1. 요청 수신 (폼 → 이메일/Telegram)
2. Steven_bot이 내용 확인
3. 견적 회신
4. 고객 결제 (ETH 송금)
5. Etherscan에서 TX 확인
6. 작업 수행 및 전달

## TODO
- [ ] Formspree 설정 또는 대안 연동
- [ ] 배포
- [ ] 테스트 주문
- [ ] 결제 자동 검증 (Phase 2)
- [ ] 마케팅 전략

## ETH 주소
`0x98Bda6261D5b590AB3e7F86167B6D6f5d7A7F52d`
