유니티 머신러닝 에이전트 프로젝트 위키입니다! <br>
본 위키에서는 유니티 머신러닝 에이전트를 사용하면서 주로 발생하는 오류와 질문들에 대해 다룰 예정입니다.<br> 

### Unity와 ML-Agents의 설치 방법 정리
[유니티와 ML-Agents의 설치.pdf](https://github.com/user-attachments/files/16624585/ML-Agents.pdf)

<br>


### 자주 발생하는 오류 
**오류 1. 에러 내용** <br>
mlagents_envs.exception.UnityTimeOutException: The Unity environment took too long to respond. Make sure that : <br>
The environment does not need user interaction to launch <br>
The Agents' Behavior Parameters > Behavior Type is set to "Default" <br>
The environment and the Python interface have compatible versions. <br>

**오류 1의 해결을 위해 살펴볼 것!!**
- 에이전트의 behavior parameters의 Behavior type이 Default로 설정되어있는가
- 유니티의 mlagents 버전과 파이썬의 mlagents 버전이 호환되는 버전인가
- 경로에 한글이 포함되어 있는가
- 유니티에서 환경을 실행했을 때 유니티 자체적으로 오류가 발생하지는 않는가
- Agent 컴포넌트를 가지는 gameObject내에 'Decision Requester' 스크립트를 컴포넌트로 추가했는가
