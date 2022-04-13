### 메인 화면
1. **User table** → 프로필 사진, 사용자 이름(__님 환영합니다), 사용자 메인화면
2. **Project table** → 소속된 멤버의 계정을 참조하여 해당 계정의 메인 화면에 프로젝트를 띄워줌 (email → project_url, title), 클릭하면 해당 프로젝트로 이동함(url)
3. **Calendar table** → 캘린더에 있는 날짜를 클릭하면 일정이 나옴, 사용자 계정을 FK로 참조하여 사용자 메인에 맞는 일정을 띄워준다. (email → date → title)
    
### 프로젝트 화면
1. **Project table** → 상단 프로젝트 제목(title), 소속 멤버 email을 이용하여 쿼리문을 통해 프로필 사진을 얻어와서 띄워줌(email → img), 생성 날짜와 수정 날짜
2. **List table** → 소속된 프로젝트 안에 Task를 띄워줌 (project_id → list_name)
3. **Task Table** → 소속 프로젝트와 리스트에 맞는 task를 보여줌(list_id) task는 간략하게 이름을 보여주고, 해당 task를 클릭하면 세부 task를 보여줌. task는 name, description, label, member, checklist, attachment 등의 다양한 기능을 가진다. 값이 여러 개인 데이터는 배열을 통해 값을 저장한다.

### Task
1. **Comment table** → 각 task는 댓글을 달 수 있다. comment table의 소속 task_id를 참조하여 댓글이 속한 task를 찾는다. 댓글을 입력한 사람의 이메일을 이용해 쿼리문으로 이름을 알아낸 후(email → name) 이름과 댓글을 같이 front에 보여준다.