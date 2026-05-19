<div align="center">

# SemiFlow MES

### 전자·반도체 제조 실행 시스템 (Manufacturing Execution System) SaaS

*멀티테넌트 아키텍처 · 실시간 WebSocket · 40개 화면 · 31개 백엔드 모듈*

<br/>

[![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org)
[![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://prisma.io)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![Socket.io](https://img.shields.io/badge/Socket.io-4-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io)
[![Turborepo](https://img.shields.io/badge/Turborepo-2-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)](https://turbo.build)

<br/>

> 🔒 **소스코드 비공개 프로젝트입니다.**
> 코드 열람·협업 문의: [bitmool1@naver.com](mailto:bitmool1@naver.com)

</div>

---

## 프로젝트 개요

SemiFlow MES는 **전자·반도체 제조 현장의 생산 실행을 End-to-End로 관리**하는 SaaS 플랫폼입니다.

작업지시 생성부터 공정 실행, 품질 검사, 재고 관리, Lot 추적, OEE 분석까지 — 현장에서 필요한 MES 기능을 단일 플랫폼에 구현했습니다.

```
계획(Plan) → 실행(Execute) → 품질(Quality) → 분석(Analyze)
```

**멀티테넌트 SaaS** 구조로 다수의 제조사가 하나의 시스템을 독립적으로 사용합니다.  
모든 데이터는 테넌트 단위로 격리되며, 신규 가입 즉시 기준 데이터가 자동 생성됩니다.

---

## 주요 기능

### 생산 관리

| 기능 | 설명 |
|------|------|
| **작업지시 (Work Order)** | 자동 번호 채번, 상태 전이(PLANNED→COMPLETED), 일괄처리(발령/보류/취소), 납기 D-N 시각화 |
| **Gantt 차트** | CSS 포지셔닝 기반 작업지시 일정 시각화, 라인별 캐파 부하 BarChart |
| **Lot 관리** | Lot 자동 생성·분할(Split)·병합(Merge), 다수 Lot 동시 분배(`lotQuantities[]`) |
| **공정 실행** | WebSocket 실시간 LIVE 배지, 자동 복원, 표준시간 vs 경과시간 비교, 공정 파라미터 입력 |
| **공정 템플릿** | SMT / Wire Bonding / PCB 조립 / 반도체 테스트 4종 하드코딩 템플릿 일괄 적용 |
| **QR·바코드 스캔** | BarcodeDetector Web API — qr_code, code_128, EAN-13 포맷, Lot 자동 연결 |

### 기준정보 (마스터 데이터)

| 기능 | 설명 |
|------|------|
| **다단계 BOM** | 자재 + 반제품(Sub-Assembly) 혼합 BOM, 평면/트리 뷰, DFS 순환 참조 검출 |
| **제품 라우팅** | 공정 순서 관리, 스테이션별 설비 자동 필터링, 다른 제품 라우팅 복사 |
| **공통코드 관리** | 제품 카테고리·단위·자재 유형 등 코드성 데이터 DB 기반 관리, 테넌트별 커스터마이징 |
| **설비 관리** | 5종 상태(IDLE/RUNNING/SETUP/MAINTENANCE/DOWN), OEE 연동, 예방보전 주기 |

### 품질 관리

| 기능 | 설명 |
|------|------|
| **품질 검사** | USL/LSL 기반 자동 PASS/MARGINAL/FAIL 판정, 검사 표준 마스터, 프리셋 6종 |
| **SPC 관리도** | X-bar/R 관리도, Cp/Cpk 공정능력 지수, 이탈점 강조 |
| **불량 파레토** | ComposedChart(Bar+Line), 80% ReferenceLine, 누적 비율 테이블 |
| **NCR/CAPA** | 부적합 보고서 등록, 시정·예방 조치 연결 |
| **검사 성적서 PDF** | pdfkit 기반 자동 생성, 회사명·WO·Lot·공정 정보·합격 판정·서명란 포함 |

### 재고 관리

| 기능 | 설명 |
|------|------|
| **4계층 재고 모델** | Warehouse → Location → InventoryItem → InventoryTransaction |
| **자재 Lot (FIFO)** | 입고일 기준 선입선출, 유효기한 만료 알림, 공급업체 Lot 번호 추적 |
| **재고 실사** | DRAFT→IN_PROGRESS→COMPLETED 워크플로우, 스냅샷·차이 자동 조정 |
| **입출고 추이 차트** | 자재 필터 시 30일 RECEIPT/ISSUE 일별 추이 자동 표시 |

### 추적성 & 분석

| 기능 | 설명 |
|------|------|
| **Lot 추적** | Backward(생산 Lot 역추적) / Forward(자재 Lot → 사용 Lot) 양방향 |
| **계보 트리뷰** | 루트 조상 탐색(최대 10레벨) + childLots 재귀 트리, lazy load |
| **OEE 분석** | 가용률·성능률·품질률 자동 계산, 다운타임 분석 |
| **자재 소모 리포트** | 계획량(BOM 기반) vs 실적량 비교, 상위 10 BarChart |
| **리드 타임 / ETC** | 작업지시별 리드 타임 분석, ETC 완료 예상 및 리스크 배지 |

### 운영 관리

| 기능 | 설명 |
|------|------|
| **예방보전 (PM)** | 설비별 보전 계획·주기·이력 관리, 기한 초과 자동 알림 이메일 |
| **알림 시스템** | 재고 부족·Lot 만료·납기 임박·예방보전 4종 실시간 집계, 헤더 Bell 배지 |
| **알림 규칙 설정** | 테넌트별 임계값·이메일 활성화 ON/OFF 커스터마이징 |
| **초기 설정 위자드** | 신규 가입 후 5단계(공장→라인→공정 템플릿→제품→완료) 온보딩 |

### 시스템 관리

| 기능 | 설명 |
|------|------|
| **사용자 관리** | 이메일 초대, 역할(6종) 변경, 비활성화 |
| **API 키 관리** | SHA-256 해시 저장, 생성 시 1회 rawKey 표시, Bearer 인증 지원 |
| **감사 로그** | POST/PATCH/DELETE 자동 기록, 변경 전/후 diff, 민감 필드 자동 마스킹 |

---

## 기술 스택

### 아키텍처

```
┌─────────────────────────────────────────────┐
│         Turborepo Monorepo                   │
│  ┌──────────────┐    ┌──────────────────┐    │
│  │  Next.js 14  │    │   NestJS 10      │    │
│  │  App Router  │◄──►│   REST API       │    │
│  │  Tailwind CSS│    │   31 Modules     │    │
│  │  Zustand     │    │   Prisma ORM     │    │
│  │  TanStack Q  │    │   WebSocket      │    │
│  └──────────────┘    └──────┬───────────┘    │
│                             │                │
│              ┌──────────────┼──────────┐     │
│              ▼              ▼          ▼     │
│         PostgreSQL        Redis     Socket.io │
│            15               7         /ws     │
└─────────────────────────────────────────────┘
```

### 프론트엔드

| 분류 | 기술 |
|------|------|
| 프레임워크 | Next.js 14 (App Router, Server Components) |
| 상태관리 | Zustand 4 (persist + hydration) + TanStack Query 5 |
| 스타일링 | Tailwind CSS 3.4 (slate 색상 시스템) |
| 차트 | Recharts 2 (BarChart, ComposedChart, LineChart, RadarChart) |
| 실시간 | Socket.io Client + `useProductionSocket` 커스텀 훅 |
| 아이콘 | Lucide React |

### 백엔드

| 분류 | 기술 |
|------|------|
| 프레임워크 | NestJS 10 (Modular Architecture) |
| ORM | Prisma 5 (PostgreSQL, 마이그레이션 자동 관리) |
| 인증 | JWT (Access 15분 + Refresh 7일 HttpOnly 쿠키) |
| 보안 | Guard 체인 (JwtAuthGuard → RolesGuard → TenantGuard) |
| 실시간 | Socket.io Gateway (`/production` namespace, tenant room) |
| 캐시 | Redis 7 (TTL 30s/60s/300s, factoryId 포함 캐시 키) |
| 이메일 | Nodemailer + Mailhog (개발) / SMTP (운영) |
| PDF | pdfkit (CommonJS, 검사 성적서 자동 생성) |
| 문서 | Swagger (OpenAPI, `localhost:4000/api/docs`) |

### 인프라

| 분류 | 기술 |
|------|------|
| 모노레포 | Turborepo 2.9 (태스크 캐싱, 병렬 빌드) |
| 컨테이너 | Docker Compose (PostgreSQL 15, Redis 7, Mailhog) |
| 런타임 | Node.js 20 LTS |
| 테스트 | Jest E2E (4스위트, 26 테스트 통과) |

---

## 데이터 모델 (핵심)

```
Tenant (멀티테넌트)
 ├── User (6 roles: SYSTEM_ADMIN ~ VIEWER)
 ├── Factory → Line → Station → Equipment
 ├── Product (isSubAssembly 반제품 지원)
 │    ├── BomItem (materialId OR subAssemblyId — 다단계 BOM)
 │    └── Routing → Process (stationId 스테이션 연결)
 ├── WorkOrder → Lot (Split/Merge 지원)
 │    └── ProcessRecord → DefectRecord / InspectionResult / MaterialConsumption
 ├── Warehouse → Location → InventoryItem → InventoryTransaction
 ├── MaterialLot (FIFO, 유효기한, 공급업체 추적)
 ├── StockTake → StockTakeItem
 ├── MaintenancePlan → MaintenanceRecord
 ├── CodeGroup → Code (공통코드 — 테넌트별)
 └── AuditLog (변경 전/후 diff 자동 기록)
```

---

## 화면 구성 (40 페이지)

<details>
<summary>전체 화면 목록 펼치기</summary>

### 기준정보 마스터 (13개)
- `/master/factories` — 공장/라인/스테이션 트리뷰
- `/master/products` — 제품 (반제품 체크박스, BOM/라우팅 카운트)
- `/master/materials` — 자재 (재고 조정 다이얼로그, 부족 경고)
- `/master/bom` — 다단계 BOM (평면/트리 뷰)
- `/master/processes` — 공정 마스터 (표준시간, 복사)
- `/master/process-templates` — 공정 템플릿 4종
- `/master/routing` — 제품 라우팅 (순서 변경, 복사)
- `/master/equipment` — 설비 (5상태, 보전 일자)
- `/master/defect-codes` — 불량 코드 (카테고리 색상)
- `/master/warehouses` — 창고
- `/master/locations` — 로케이션 (타입 5종)
- `/master/material-lots` — 자재 Lot (잔여수량, 만료일, KPI)
- `/master/inspection-standards` — 검사 표준 (USL/LSL/타겟)

### 재고 관리 (4개)
- `/inventory` — 재고 현황 (품목별/위치별, CSV 내보내기)
- `/inventory/movements` — 입출고/이동/조정 4탭
- `/inventory/transactions` — 이력 + 30일 추이 차트
- `/inventory/stock-take` — 재고 실사 워크플로우

### 작업지시 (4개)
- `/work-orders` — 서버 페이지네이션, 정렬, 일괄처리
- `/work-orders/new` — 생성 (자재 재고 사전 검증)
- `/work-orders/[id]` — 상세 (Lot 분할/병합, 자재 할당)
- `/work-orders/gantt` — Gantt 차트 + 캐파 BarChart

### 공정 실행 (2개)
- `/production` — Lot 그룹핑 아코디언, LIVE 배지, QR 스캔
- `/production/[lotId]` — 공정 실행 (파라미터 입력, WebSocket)

### 추적성 (2개)
- `/traceability` — Backward/Forward 모드
- `/traceability/[lotId]` — 타임라인 + 계보 트리뷰

### 품질 관리 (3개)
- `/quality/inspection` — 2단계 흐름, MARGINAL 판정, PDF 다운로드
- `/quality/defects` — 불량 처리 (Disposition 5종)
- `/quality/ncr` — NCR/CAPA

### 리포트 (9개)
- 일일/주간/작업지시별/OEE/불량 파레토/SPC 관리도/자재 소모/리드 타임/ETC

### 설정 (8개)
- `/settings` — 테넌트 기본 설정
- `/settings/profile` — 사용자 프로필 관리
- `/settings/rbac` — 역할 기반 권한 관리 (RBAC)
- `/settings/users` — 사용자 초대 및 관리
- `/settings/codes` — 공통코드 관리
- `/settings/api-keys` — API 키 발급 및 관리
- `/settings/notifications` — 알림 규칙 설정
- `/settings/audit-log` — 데이터 변경 감사 로그

### 기타 (8개)
- `/` — 대시보드 (WebSocket 5종 이벤트 실시간 갱신)
- `/login` — 사용자 로그인
- `/register` — 신규 테넌트 회원가입
- `/notifications` — 알림 센터
- `/maintenance` — 예방보전
- `/onboarding` — 5단계 초기 설정 위자드
- `/forgot-password`, `/reset-password` — 비밀번호 재설정

</details>

---

## 역할 및 권한 (RBAC)

| 역할 | 한국어 | 주요 권한 |
|------|--------|----------|
| `SYSTEM_ADMIN` | 시스템 관리자 | 전체 테넌트 접근 |
| `TENANT_ADMIN` | 관리자 | 사용자 관리, 전체 마스터, 감사 로그 |
| `MANAGER` | 매니저 | 작업지시 생성·발령, 자재 할당, 리포트 |
| `ENGINEER` | 엔지니어 | 기준정보 편집, 설비·보전, 불량 판정 |
| `OPERATOR` | 오퍼레이터 | 공정 실행, 양품/불량 입력, QR 스캔 |
| `VIEWER` | 뷰어 | 읽기 전용 |

NestJS Guard 체인: `JwtAuthGuard → RolesGuard → TenantGuard`  
Permission 코드 기반 세분화 권한 관리 (RBAC 모듈)

---

## 핵심 구현 포인트

### 멀티테넌트 격리
- 공유 DB + Row Level 필터링 방식 (모든 테이블 `tenantId` 컬럼)
- `TenantGuard`가 모든 요청에서 JWT `tenantId` ↔ 데이터 `tenantId` 일치 검증
- 신규 테넌트 가입 시 시스템 역할 + 공통코드 자동 seed

### 실시간 WebSocket
```
Server emit 5종 이벤트:
processStarted / processCompleted / outputRecorded /
workOrderCompleted / equipmentStatusChanged

→ 대시보드: 5종 이벤트 모두 감지 → TanStack Query invalidate
→ 공정 실행 목록: LIVE 배지, silent reload
→ 공정 실행 상세: WebSocket + 30초 폴링 fallback
```

### 다단계 BOM + ATO 모드
```
expandBom() 재귀 함수:
완제품 BOM → 반제품 BOM → leaf 원자재까지 집계

ATO 모드 (useSubAssemblyStock=true):
반제품 재고 직접 차감 (하위 BOM 펼침 생략)
```

### 자재 할당 멱등성
```
ISSUE 트랜잭션 존재 여부 사전 확인 →
이미 할당된 경우 재할당 차단 (이중 차감 방지)
```

### SPC 관리도 (통계 계산)
```
X-bar/R 관리도:
UCL/LCL = X̄̄ ± A₂R̄  (SPC 상수 테이블 n=2~10)
Cp = (USL-LSL) / 6σ
Cpk = min(USL-μ, μ-LSL) / 3σ
```

---

## E2E 테스트

```
4개 스위트 / 26개 테스트 — 전체 통과

├── auth.e2e-spec.ts         — 회원가입, 로그인, 토큰 갱신
├── work-order.e2e-spec.ts   — 작업지시 CRUD, 상태 전이, 자재 할당
├── production.e2e-spec.ts   — 공정 시작/실적/완료, 수량 검증
└── tenant-isolation.e2e-spec.ts — 멀티테넌트 데이터 격리
```

---

## 시드 데이터 규모

| 항목 | 수량 |
|------|------|
| 제품 | 11개 (반제품 4개 포함) |
| 자재 | 16개 |
| 불량 코드 | 20개 |
| 작업지시 | 73건 (30일 분량) |
| Lot | 109건 |
| 공정 실적 | 89건 |
| BOM 항목 | 28건 (자재 20 + 반제품 8) |

---

## 개발 기간 & 규모

| 항목 | 내용 |
|------|------|
| 개발 기간 | 2026년 4~5월 (약 5주) |
| 백엔드 모듈 | 31개 NestJS 모듈 |
| 프론트엔드 페이지 | 40개 (mock 데이터 없이 전량 API 연동) |
| API 엔드포인트 | 100+ REST |
| Prisma 모델 | 30+ 모델, 8개 migration |
| 문서 | 16개 MD 파일 (아키텍처·API·스키마·화면설계서 등) |

---

## 문의

> 소스코드 열람, 기술 협업, 채용 관련 문의

📧 **[bitmool1@naver.com](mailto:bitmool1@naver.com)**

---

<div align="center">

*SemiFlow MES — Built with Next.js · NestJS · TypeScript · PostgreSQL*

</div>
