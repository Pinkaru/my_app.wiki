# Jenkins CI/CD 통합 계획

## 1. 프로젝트 개요

### 현재 상태
- **프로젝트**: Node.js Express + MongoDB 방문자 카운터 애플리케이션
- **Jenkins 연동**: 기본 연동 완료 (simple echo 테스트만 수행)
- **테스트**: 현재 테스트 코드 없음 (`npm test`가 에러 반환)
- **빌드 도구**: npm scripts 사용

### 목표
Jenkins를 통해 자동화된 빌드, 테스트, 배포 파이프라인 구축

## 2. CI/CD 파이프라인 설계

### 2.1 파이프라인 스테이지 구성

```
빌드 → 정적 분석 → 단위 테스트 → 통합 테스트 → 배포 준비 → 알림
```

#### Stage 1: 환경 설정 (Setup)
- Node.js 버전 확인 (>= 18.0.0)
- 의존성 설치 (`npm ci` 사용 - 더 빠르고 안정적)
- 환경 변수 설정

#### Stage 2: 정적 코드 분석 (Static Analysis)
- **ESLint**: 코드 품질 검사
- **Prettier**: 코드 포맷 검사
- 목적: 코드 스타일 통일 및 잠재적 버그 조기 발견

#### Stage 3: 단위 테스트 (Unit Tests)
- **테스트 프레임워크**: Jest 또는 Mocha + Chai
- **테스트 대상**:
  - MongoDB 스키마 검증
  - 비즈니스 로직 테스트 (카운터 증가, 리셋, 설정)
  - 유틸리티 함수 테스트
- **커버리지**: 최소 70% 목표
- **실행**: MongoDB 모킹 환경에서 수행

#### Stage 4: 통합 테스트 (Integration Tests)
- **테스트 프레임워크**: Supertest + Jest
- **테스트 대상**:
  - HTTP 엔드포인트 테스트
  - 실제 DB 연동 테스트 (Test DB 사용)
  - E2E 시나리오 테스트
- **환경**: Docker Compose로 MongoDB 테스트 인스턴스 실행

#### Stage 5: 빌드 및 아티팩트 생성 (Build)
- 프로덕션 의존성만 포함된 빌드
- Docker 이미지 생성 (옵션)
- 아티팩트 아카이브

#### Stage 6: 배포 (Deploy - 옵션)
- 개발 환경 자동 배포
- 스테이징 환경 자동 배포
- 프로덕션은 수동 승인 후 배포

#### Stage 7: 알림 (Notification)
- 성공/실패 결과 알림
- GitHub Commit Status 업데이트

## 3. 테스트 전략 상세

### 3.1 단위 테스트 (Unit Tests)

#### 테스트 구조
```
test/
├── unit/
│   ├── models/
│   │   └── data.test.js          # Data 모델 테스트
│   ├── utils/
│   │   └── validation.test.js    # 유틸리티 함수 테스트
│   └── services/
│       └── counter.test.js       # 카운터 서비스 로직 테스트
```

#### 테스트 항목
1. **MongoDB 모델 테스트**
   - 스키마 검증 (name, count 필드)
   - unique constraint 테스트
   - default 값 테스트

2. **비즈니스 로직 테스트**
   - 카운터 증가 로직
   - 카운터 리셋 로직
   - 카운터 값 설정 로직
   - 에러 핸들링

3. **입력 검증 테스트**
   - count 파라미터 검증
   - 숫자 변환 테스트
   - 경계값 테스트

#### 도구
- **Jest**: 테스트 러너 및 assertion 라이브러리
- **mongodb-memory-server**: 인메모리 MongoDB (빠른 단위 테스트)
- **jest-mock-extended**: 모킹 라이브러리

### 3.2 통합 테스트 (Integration Tests)

#### 테스트 구조
```
test/
├── integration/
│   ├── routes/
│   │   ├── index.test.js         # GET / 테스트
│   │   ├── reset.test.js         # GET /reset 테스트
│   │   └── set.test.js           # GET /set/* 테스트
│   └── database/
│       └── connection.test.js     # DB 연결 테스트
```

#### 테스트 항목
1. **API 엔드포인트 테스트**
   - `GET /`: 방문 카운트 증가 및 페이지 렌더링
   - `GET /reset`: 카운터 초기화
   - `GET /set/count?count=N`: 쿼리 파라미터로 카운터 설정
   - `GET /set/:num`: 경로 파라미터로 카운터 설정
   - `404 handler`: 존재하지 않는 경로 테스트

2. **데이터베이스 통합 테스트**
   - MongoDB 연결 성공/실패
   - 데이터 CRUD 작업
   - 트랜잭션 테스트

3. **E2E 시나리오**
   - 최초 방문 → 카운트 증가 → 리셋 → 재방문
   - 동시 요청 처리 테스트

#### 도구
- **Supertest**: HTTP assertion 라이브러리
- **Docker Compose**: 테스트용 MongoDB 컨테이너
- **Jest**: 테스트 러너

### 3.3 테스트 환경 설정

#### 환경 변수
```
NODE_ENV=test
MONGODB_URI=mongodb://localhost:27017/myapp_test
PORT=3001
```

#### Docker Compose (테스트용)
```yaml
version: '3.8'
services:
  mongodb-test:
    image: mongo:7
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_DATABASE=myapp_test
```

## 4. Jenkinsfile 구현 계획

### 4.1 필수 플러그인
- **NodeJS Plugin**: Node.js 환경 설정
- **Docker Plugin**: Docker 컨테이너 관리
- **GitHub Plugin**: GitHub 통합
- **Email Extension Plugin**: 이메일 알림
- **JUnit Plugin**: 테스트 결과 리포팅

### 4.2 Jenkinsfile 구조

```groovy
pipeline {
    agent any

    environment {
        NODE_VERSION = '18'
        MONGODB_URI = 'mongodb://mongodb-test:27017/myapp_test'
        NODE_ENV = 'test'
    }

    stages {
        stage('Setup') {
            // Node.js 설치 및 의존성 설치
        }

        stage('Lint') {
            // ESLint, Prettier 검사
        }

        stage('Unit Tests') {
            // Jest 단위 테스트 실행
        }

        stage('Integration Tests') {
            // Supertest 통합 테스트 실행
        }

        stage('Build') {
            // 프로덕션 빌드
        }

        stage('Archive') {
            // 아티팩트 저장
        }
    }

    post {
        always {
            // 테스트 결과 발행
            // 정리 작업
        }
        success {
            // 성공 알림
        }
        failure {
            // 실패 알림
        }
    }
}
```

## 5. 단계별 구현 로드맵

### Phase 1: 테스트 인프라 구축 (1-2일)
1. **테스트 프레임워크 설치**
   ```bash
   npm install --save-dev jest supertest mongodb-memory-server
   npm install --save-dev @types/jest @types/supertest
   ```

2. **Jest 설정 파일 생성** (`jest.config.js`)
   - 테스트 환경 설정
   - 커버리지 설정
   - 모듈 경로 설정

3. **테스트 디렉토리 구조 생성**
   ```
   test/
   ├── unit/
   ├── integration/
   ├── fixtures/
   └── helpers/
   ```

4. **Docker Compose 파일 생성** (통합 테스트용 MongoDB)

### Phase 2: 단위 테스트 작성 (2-3일)
1. **MongoDB 모델 테스트**
   - Data 스키마 검증 테스트
   - CRUD 작업 모킹 테스트

2. **비즈니스 로직 테스트**
   - 카운터 로직을 별도 서비스로 분리
   - 각 함수별 단위 테스트 작성

3. **유틸리티 함수 테스트**
   - 입력 검증 함수 테스트
   - 에러 핸들링 테스트

### Phase 3: 통합 테스트 작성 (2-3일)
1. **API 엔드포인트 테스트**
   - 각 라우트별 HTTP 요청/응답 테스트
   - 상태 코드 검증
   - 응답 데이터 검증

2. **데이터베이스 통합 테스트**
   - 실제 MongoDB 연결 테스트
   - 데이터 영속성 테스트

3. **E2E 시나리오 테스트**
   - 실제 사용자 플로우 테스트

### Phase 4: Jenkinsfile 업데이트 (1일)
1. **기본 파이프라인 구조 생성**
   - Stage 정의
   - 환경 변수 설정

2. **각 Stage 구현**
   - Setup: `npm ci`
   - Lint: `npm run lint`
   - Test: `npm test`
   - Build: production dependency 설치

3. **Docker 통합**
   - MongoDB 컨테이너 시작/종료
   - 테스트 환경 격리

### Phase 5: Jenkins 설정 및 테스트 (1일)
1. **Jenkins 플러그인 설치**
   - NodeJS Plugin
   - Docker Plugin

2. **Jenkins 크레덴셜 설정**
   - GitHub 액세스 토큰
   - Docker Hub 크레덴셜 (필요시)

3. **Webhook 설정**
   - GitHub push 이벤트 시 자동 빌드

4. **파이프라인 테스트**
   - 각 Stage별 동작 확인
   - 에러 시 알림 확인

### Phase 6: 최적화 및 문서화 (1일)
1. **성능 최적화**
   - 캐싱 전략 (node_modules)
   - 병렬 테스트 실행

2. **문서 업데이트**
   - README에 테스트 실행 방법 추가
   - CI/CD 배지 추가

3. **모니터링 설정**
   - 빌드 성공률 추적
   - 테스트 커버리지 추적

## 6. 예상 파일 변경 사항

### 신규 파일
- `jest.config.js`: Jest 설정
- `docker-compose.test.yml`: 테스트용 Docker Compose
- `test/`: 테스트 디렉토리 및 모든 테스트 파일
- `.env.test`: 테스트 환경 변수

### 수정 파일
- `package.json`: 테스트 스크립트 및 devDependencies 추가
- `Jenkinsfile`: 전체 파이프라인 재구성
- `app.js`: 테스트 가능하도록 리팩토링 (필요시)
  - 서버 시작 로직과 앱 설정 분리
  - `module.exports = app` 추가

### package.json 스크립트 추가
```json
{
  "scripts": {
    "test": "jest",
    "test:unit": "jest --testPathPattern=test/unit",
    "test:integration": "jest --testPathPattern=test/integration",
    "test:coverage": "jest --coverage",
    "test:watch": "jest --watch",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

## 7. 성공 지표 (KPI)

### 테스트 관련
- **코드 커버리지**: 최소 70% (목표 80%)
- **테스트 실행 시간**: 5분 이내
- **테스트 안정성**: Flaky test 0%

### CI/CD 관련
- **빌드 성공률**: 95% 이상
- **평균 빌드 시간**: 10분 이내
- **배포 빈도**: 하루 1회 이상 (개발 환경)

### 품질 관련
- **ESLint 에러**: 0개
- **Prettier 위반**: 0개
- **보안 취약점**: Critical/High 0개

## 8. 리스크 및 대응 방안

### 리스크 1: 테스트 환경 격리 실패
- **대응**: Docker Compose로 독립적인 MongoDB 인스턴스 사용
- **백업**: mongodb-memory-server로 인메모리 DB 사용

### 리스크 2: 테스트 실행 시간 증가
- **대응**: 병렬 테스트 실행, 캐싱 활용
- **백업**: 단위 테스트만 필수로 설정, 통합 테스트는 주기적 실행

### 리스크 3: Jenkins 리소스 부족
- **대응**: 경량 테스트 전략, 불필요한 Stage 제거
- **백업**: GitHub Actions로 마이그레이션 검토

### 리스크 4: 레거시 코드 테스트 어려움
- **대응**: 점진적 리팩토링, 테스트 가능한 구조로 개선
- **백업**: 통합 테스트 중심으로 커버리지 확보

## 9. 참고 자료

### 테스트
- [Jest 공식 문서](https://jestjs.io/)
- [Supertest GitHub](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)

### Jenkins
- [Jenkins Pipeline 문서](https://www.jenkins.io/doc/book/pipeline/)
- [NodeJS Plugin](https://plugins.jenkins.io/nodejs/)
- [Docker Pipeline Plugin](https://plugins.jenkins.io/docker-workflow/)

### 모범 사례
- [Node.js Testing Best Practices](https://github.com/goldbergyoni/nodebestpractices#4-testing-and-overall-quality-practices)
- [CI/CD Best Practices](https://www.jenkins.io/doc/book/pipeline/pipeline-best-practices/)

## 10. 다음 단계

1. ✅ 이 계획서 작성 및 Wiki 등록
2. ⬜ Phase 1 시작: 테스트 인프라 구축
3. ⬜ Phase 2: 단위 테스트 작성
4. ⬜ Phase 3: 통합 테스트 작성
5. ⬜ Phase 4: Jenkinsfile 업데이트
6. ⬜ Phase 5: Jenkins 설정 및 테스트
7. ⬜ Phase 6: 최적화 및 문서화

---

**작성일**: 2025-10-07
**작성자**: pinkaru-bot
**버전**: 1.0
