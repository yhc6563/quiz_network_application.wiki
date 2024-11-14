Quiz Game Application Protocol
Table of Contents
[Connection](https://github.com/yhc6563/quiz_network_application/wiki/_new#connection)
[Message Formats](https://github.com/yhc6563/quiz_network_application/wiki/_new#message-formats)
[Protocol Flow](https://github.com/yhc6563/quiz_network_application/wiki/_new#protocol-flow)
[Exception Handling](https://github.com/yhc6563/quiz_network_application/wiki/_new#exception-handling)
[Multi-Client Support](https://github.com/yhc6563/quiz_network_application/wiki/_new#multi-client-support)
1. Connection
클라이언트가 서버에 접속할 때, 서버는 클라이언트의 연결을 기다립니다.
클라이언트가 서버와 연결을 하면, 서버는 Socket을 통해 클라이언트와 연결됩니다.
연결 완료 후, 클라이언트는 서버가 보내는 퀴즈 메시지를 받습니다.
2. Message Formats
2-1. Quiz Message (퀴즈 메시지)
퀴즈 질문은 문자열 형식으로 전달됩니다.
예시: Quiz : 5 * 10
2-2. Client Answer Message (클라이언트 정답 메시지)
클라이언트는 사용자의 입력을 통해 서버에게 정답을 \n 문자로 끝나는 문자열 형식으로 전달합니다.
예시: 1\n
2-3. Server Feedback Message (서버 피드백 메시지)
서버는 클라이언트가 보낸 정답이 맞았는지 여부를 문자열로 전송합니다.
예시: Correct\n 또는 Incorrect\n
2-4. Final Score Message (최종 점수 메시지)
모든 퀴즈가 종료된 후, 서버는 클라이언트에게 최종 점수를 문자열 형식으로 전송합니다.
예시: Final score : 3\n
3. Protocol Flow
클라이언트와 서버가 연결되면, 서버는 순차적으로 클라이언트에게 퀴즈를 전송합니다.
클라이언트는 각 답변을 입력하고, 답변은 서버에게 전송됩니다.
서버는 답변을 확인한 후, Correct 또는 Incorrect를 클라이언트에게 전달합니다.
정답일 경우 score를 +1 합니다.
모든 퀴즈가 끝난 이후, 서버는 클라이언트에게 최종 점수를 전달합니다.
4. Exception Handling
클라이언트가 예상치 못한 메시지 형식을 보내거나 연결이 끊어질 경우 예외 처리를 수행합니다.
연결 문제가 발생할 경우, 연결을 종료하고 클라이언트는 오류 메시지를 출력합니다.
5. Multi-Client Support
이 애플리케이션은 스레드풀과 Runnable 인터페이스를 사용하여 다수의 클라이언트가 동시에 접속할 수 있도록 설계되었습니다.
서버는 최대 5명의 클라이언트까지 동시 연결을 허용하며, 각각의 클라이언트는 독립적인 스레드에서 처리됩니다.