## 역할

게임 내 전역 매니저 역할을 합니다. 각종 자원 및 메모리 관리, 게임 루프의 수행 등을 담당합니다.

## 타입 정의(alias declaration)

```C++
using Nodes = std::vector<Node*>;
using Refs = std::vector<Ref*>;
using EventNodes = std::map<EventType, Nodes>;
```

##메소드

[[Director::getInstance]]  
[[Director::releaseInstance]]  
[[Director::gameLoop]]  
[[Director::end]]  
[[Director::render]]  
[[Director::startScene]]  
[[Director::changeScene]]  
[[Director::getRunningScene]]  
[[Director::registerRenderer]]  
[[Director::getRenderer]]  
[[Director::getKeyManager]]  
[[Director::getMouse]]  
[[Director::registerEvent]]  
[[Director::clearEvent]]  
[[Director::autoRelease]]  
[[Director::WndProc]]  

##매크로

디렉터 내부의 몇몇 함수들은 굉장히 빈번히 호출되는데, 호출시 코드 길이가 굉장히 길어 불편한 경우가 많습니다. 이들 함수들은 간략히 호출 가능한 매크로 함수를 제공합니다.

```C++
#define GET_KEY_MANAGER() SeaWood::Director::getInstance()->getKeyManager()
#define GET_RENDERER() SeaWood::Director::getInstance()->getRenderer()
```