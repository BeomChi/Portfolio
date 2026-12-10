# Portfolio Repository

게임 클라이언트 프로그래머를 목표로 진행한 프로젝트와
개발 과정에서 학습하고 적용한 기술을 정리한 포트폴리오입니다.

## Portfolio

[📄 Protfolio PPT](https://docs.google.com/presentation/d/1C_k7hcBY3mDmqo_5iQ70KY-Szn-7bWTjcvwjaSbnEJ4/edit?usp=sharing)

---

## Projects

### HoloCure Clone

**C++ / C++20 / WinAPI / GDI / Direct3D 11 / HLSL**

WinAPI와 C++를 기반으로 제작한 HoloCure 클론 프로젝트입니다.

기존에는 GDI 기반으로 게임을 구현했으며, 이후 기존 게임의 구조와 동작을 유지하면서 Direct3D 11 기반 자체 엔진으로 렌더링 시스템을 이전하는 작업을 진행했습니다.

일부 초기 엔진 기반 코드는 온라인 강의 자료를 활용했으며, 프로젝트 진행 과정에서 필요한 시스템을 추가하고 기존 코드를 수정·개선했습니다.

**주요 구현**

- Scene 기반 게임 구조 및 게임 루프
- Input / Sound / Resource 관리
- Player / Monster FSM
- AABB 기반 충돌 처리
- Equipment / Weapon 시스템
- Signal 기반 객체 간 이벤트 전달
- UI Layout 시스템 및 JSON 저장·불러오기
- Object Pool을 활용한 객체 재사용
- Direct3D 11 기반 2D 렌더링 시스템 이전

**Direct3D 11 마이그레이션**

- Direct3D 11 디바이스 및 렌더링 파이프라인 구성
- Vertex / Index Buffer 및 Input Layout 관리
- HLSL 기반 Vertex Shader / Pixel Shader 작성
- Transform 계층 및 Camera 좌표 변환
- RenderManager를 통한 게임 오브젝트와 UI 렌더링 분리
- Collider 디버그 렌더링 구현
- 기존 GDI 기반 게임 기능을 Direct3D 11 렌더링 구조로 이전

**주요 문제 해결 경험**

- 부모 Transform의 스케일 계산 및 적용 오류 수정
- 애니메이션 전환 중 Keyframe 인덱스 범위 초과 문제 해결
- SpriteTextRenderer 렌더링 분기 문제 수정
- Object Pool 반환 객체가 렌더링 대상에 남는 문제 개선
- Scene 종료 시 Collider 제거 순서로 인한 크래시 수정
- 실행 파일 기준 Resource / Data 경로 관리 방식 개선

**개발 과정에서 학습한 내용**

- 객체 수명 및 포인터 관리
- RAII 및 스마트 포인터
- STL 컨테이너 활용
- 객체 간 의존성 및 책임 분리
- 렌더링 파이프라인과 GPU 리소스 관리
- 기존 시스템을 새로운 렌더링 구조로 이전하는 과정에서의 문제 분석 및 디버깅

[🔗 HoloCure Repository](https://github.com/BeomChi/HoloCureClone.git)


---

### Project Cube

**C# / Unity**

2인 팀으로 제작한 3D 액션 게임 프로젝트입니다.

**담당**

- Player Entity
- 플레이어 전투 시스템
- 근접 / 원거리 공격
- Guard / Parry
- Monster AI
- FSM 기반 몬스터 행동
- NavMesh 기반 추적
- Monster Pool

->[🔗 Project Cube Repository](https://github.com/BeomChi/Project-Cube-Repository.git)
