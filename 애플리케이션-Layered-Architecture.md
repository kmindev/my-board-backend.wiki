## 1️⃣ Presentation Layer (표현 계층) – Controller
역할
- 사용자 요청을 해석하고 응답을 반환
- UI 또는 클라이언트와 직접 통신
- DTO(Request/Response)를 통해 데이터 전달

주요 책임
- Presentation Layer와 Domain Layer, Infrastructure Layer를 연결
- 유스케이스 단위의 업무 흐름 조율
- 요청 형식 검증

## 2️⃣ Application Layer (응용 계층) – Service / UseCase
역할
- Presentation Layer와 Domain Layer, Infrastructure Layer를 연결
- 유스케이스 단위의 업무 흐름 조율
- 트랜잭션 관리, 엔티티 조회/저장, DTO 변환

주요 책임
- 트랜잭션 단위 처리
- DTO ↔ Domain 변환
- Repository 호출 → 데이터 상태 변경
- 일부 인증/인가 로직 (DB 조회 필요 시)
- 파라미터 검증 (논리적 오류)

## 3️⃣ Domain Layer (도메인 계층) – Model / Domain Service
역할
- 비즈니스 핵심 규칙과 상태 관리
- Entity를 통해 도메인 로직 실행
- 업무 상황에 따른 상태 제어

주요 책임
- 도메인 객체 생성 및 검증
- 상태 변경 로직, 도메인 규칙 처리
- 외부 시스템 의존 없이 순수 비즈니스 로직만 포함

## 4️⃣ Infrastructure Layer (인프라 계층)
역할
- DB, 메시징 시스템 등 외부 API와의 통신 담당
- 도메인/응용 계층에 데이터 제공

주요 책임
- Persistence Layer 구현
- 데이터 저장, 조회, 삭제 등 외부 자원 관리
- Domain → Entity 변환, Entity → Domain 변환




  
  