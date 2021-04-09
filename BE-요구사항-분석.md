## 인프라 구축

- Mockup API 구축 : DB나 상세 로직 구현 이전에 클라이언트에서 사용할 수 있도록 API 구축
    - 이슈 : [Mockup API 구축](https://github.com/Dae-Hwa/todo-list/issues/5)
    - PR : [Mockup api 생성](https://github.com/Dae-Hwa/todo-list/pull/13)

- AWS 세팅 : EC2 인스턴스에 서버 구동
    - 이슈 : [AWS 세팅](https://github.com/Dae-Hwa/todo-list/issues/8)

- ERD 작성 : 데이터 베이스 모델 설계
    - 이슈 : [ERD 그리기](https://github.com/Dae-Hwa/todo-list/issues/6)

- DB 구축 : 작성된 ERD를 기반으로 AWS 인스턴스에 DB 구축
    - 이슈 : [DB 세팅](https://github.com/Dae-Hwa/todo-list/issues/7)

## 기능 구현

- Task
    - 종류(TaskType) 별로 구분이 가능해야 한다.
        - 종류 별 개수 카운트가 가능해야 한다.
    - 박스를 옮기면 위치가 바뀌어야 한다.
        - previousId를 저장하여 링크드 리스트와 유사한 구조로 id를 참조하는 구조 사용
        - 가장 위에 있는 항목은 previousId를 -1로 지정한다.

- ActivityLog
    - 모든 사용자의 활동 내역 조회 가능해야 함.
    - 행동(명령), Task 명, 사용자 명, TaskType, 시간
        - 이동하기는 구조가 다르다(이전 종류가 포함되어야 한다)