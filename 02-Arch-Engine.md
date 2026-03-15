# 엔진 아키텍쳐 v0.52

## 클래스 다이어그램

```mermaid
classDiagram
    Component <|-- Monobehavior
    Monobehavior <.. GameObject
    
    InputManager <--o GameManager 

    Component <|-- Renderer
    Renderer <--o RendererManager
    RendererManager <--o GameManager

    Inputable <--o InputManager

    Vector2D "1" <--* "1" Renderer
    Vector2D "1" <--* "1" GameObject
    Component "0..n" <--* "1" GameObject
    GameObject "0..n" <--* "1" Scene
    Scene <--o SceneManager
    SceneManager <--o GameManager
    

    class Component{
    }
    <<abstract>> Component

    class Monobehavior{
        +void *Update*()
    }
    <<abstract>> Monobehavior

    class Vector2D{
        +float x
        +float y
    }
    <<struct>> Vector2D

    class Renderer{
        -bool mShouldDraw
        -Vector2D mScreenLocation
        -string[] mTexts
        -ConsoleColor mColor

        +void Draw()
    }
    <<abstract>> Renderer
    
    class Inputable{
        +void *Input*()
    }
    <<interface>> Inputable
    
    class GameObject{
        -HashSet~Component~ mComponents
        -HashSet~Monobehavior~ mMonobehaviors

        +void *Update*()
    }
    <<abstract>> GameObject

    
    class Scene{
        -HashSet~GameObject~ mGameObjects

        +void *Update*()
    }
    <<abstract>> Scene

    class SceneManager{
        -Scene mActiveScene

        +void *Update*()
    }

    class InputManager{
        -HashSet~Inputable~ mInputs

        +short GetAsyncKeyState()$
        +bool IsCurrentKeyDown()$
        +void *Input*()
    }
    class RendererManager{
        -HashSet~Renderer~ mRenderers

        +void *Render*()
    }

    class GameManager{
        -SceneManager mSceneManager
        -InputManager mInputManager
        -RendererManager mInputManager

        -void SyncInputGameObjects()
        -void SyncRenderComponents()
        +void GameLoop()
    }
```





## 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant GM as GameManager
    participant IM as InputManager
    participant SM as SceneManager
    participant S as Scene
    participant RM as RendererManager

    loop GameLoop
        Note over GM, RM: [1. 입력]
        GM->>+IM: Input()
        Note right of IM: 기존에 등록된<br/>Inputable 객체 Set 순회

        Note over GM, RM: [2. 업데이트]
        GM->>+SM: Update()
        SM->>+S: Update()
        Note right of S: GameObject 순회 및<br/>신규/삭제 게임오브젝트 및 컴포넌트 Inputable, Renderer 전달 받음
        S-->>-SM: return (생성/삭제 Inputable 객체, Renderer 컴포넌트 전달)
        SM-->>-GM: return (생성/삭제 Inputable 객체, Renderer 컴포넌트 전달)

        Note over GM, RM: [3. 렌더]
        GM->>+RM: Render()
        Note right of RM: 업데이트된 mRenderers<br/>Set을 바탕으로 출력
        RM-->>-GM: 

        Note over GM, RM: [4. 생성/삭제 Inputable, Renderer 동기화]
        rect rgb(200, 220, 255)
            Note right of GM: 생성/삭제 컴포넌트 매니저와 동기화
            GM->>IM: Inputable 객체들 동기화(생성/삭제 Inputable 실체화 객체들)
            GM->>RM: Renderer컴포넌트 동기화(생성/삭제 Renderer 컴포넌트들)
        end
    end
```