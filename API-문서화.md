1. 컨트롤러 테스트 코드 상단에 @AutoConfigureRestDocs를 추가한다.
    ```java
       @DisplayName("회원 - Controller 테스트")
       @WebMvcTest
       @AutoConfigureRestDocs
       @import(RestDocsConfiguration.class)
       class MemberControllerTest {
           ...
       }
    ```
2. mockMvc의 andDo()메소드로 다음 두개의 메소드를 추가한다.
    ```java
        // 예시
        mockMvc.perform(post("/api/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("token").value("dani"))
                // 아래 두 줄 추가! print()는 snippet으로 나타날 결과를 보기 위함이므로 선택사항. documnet 내부는 "{도메인명}/{기능}" 으로 작성할 것
                .andDo(print())
                .andDo(document("member/login"));
    ``` 
3. 해당 테스트를 성공시켜 backend/generated-snippets/{domain}/{기능}/ 하위 경로의 http-request.adoc, http-response.adoc 파일이 정상적으로 생성되었는지 확인한다. (asciidoc 플러그인 설치)

4. src/docs/asciidoc/ 폴더 하위에 member.adoc을 참고해 문서화 문법을 작성한다. 아래는 예시와 설명이다
    ```xml
    # = 는 markdown의 #에 해당한다. = 하나당 문단의 depth가 1씩 늘어난다
    # include 는 불러들여올 snippet의 위치이다. include::{snippets}/파일위치/http-request.adoc[] 식으로 가져온다.
    # 아래와 같은 양식으로 작성한다.
    == Member(멤버) 
    === 멤버 로그인 / 회원가입
    ==== Request
    include::{snippets}/member/login/http-request.adoc[]
    ==== Response
    include::{snippets}/member/login/http-response.adoc[]
    ```

5. 만약 index.adoc에 내가 생성한 xxx.adoc이 없다면 다음과 같이 추가한다.
    ```xml
    ...
    include::member.adoc[]
    include::내가추가한파일.adoc[]
    ...
    ```

6. build.gradle에서 asciidoctor 명령 옆에 화살표를 실행시켜 build/asciidoc/html5/index.html이 제대로 생성되는지 확인한다.

7. 문서를 실제로 띄워보고 싶으면 터미널에서
   ```
     ./gradlew clean bootJar
     java -jar build/libs/*.jar
   ```
   을 통해 서버를 구동시키고 localhost:8080 에서 확인한다.