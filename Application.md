## 역할

게임이 돌아가는 윈도우와 관련된 자원들을 관리하는 클래스입니다. 게임을 만들 때 기본적으로 이 클래스를 상속받아 자신의 게임에 적합한 Application 클래스를 작성해 사용하는 것이 좋습니다. Application 클래스는 싱글톤으로 작성되어 있습니다.

## 메소드

[[Application::getInstance]]  
[[Application::init]]  
[[Application::run]]  
[[Application::getWindowHandle]]  
[[Application::getInstanceHandle]]  
[[Application::setClientSize]]  
[[Application::getClientSize]]  
[[Application::getAspectRatio]]  
[[Application::getTitle]]  
[[Application::setTitle]]  

### 가상 함수
[[Application::onCreate]]  