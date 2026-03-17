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

### SceneManager

```mermaid
sequenceDiagram
    participant GM as GameManager
    participant SM as SceneManager
    participant S as Scene
    participant GO as GameObject

    loop GameLoop
        Note over GM, GO: [1. Init - New객체Set 순회 - 깨우기]
        GM->>+SM: ActiveScene.Init()
        SM->>+S: Init() - 기존 Set으로 옮기고 SyncSet.new객체Set 추가
        Note right of S: 기존에 등록된<br/>newGameObjects 객체들 Set 순회
        S->>+GO: Init() - 기존 Set으로 옮기고 SyncSet.new객체Set 추가
        Note right of GO: 기존에 등록된<br/>newComponents 객체들 Set 순회
        
        GO-->>-S:
        S-->>-SM:
        SM-->>-GM:
        
        Note over GM: [2. InputManager.Input 입력 순회]

        Note over GM, GO: [3. Update - 기존 객체 Set 순회 - Update 함수들 호출]
        GM->>+SM: ActiveScene.Update()
        SM->>+S: Update() - 기존 GameObjects 객체들 Set 순회 - Update 함수 호출
        S->>+GO: Update() - 기존 Components 객체들 Set 순회 - Update 함수 호출
        Note right of GO: Update 함수 로직에 의한 <br/>신규/삭제 게임오브젝트 및 컴포넌트 SyncSet.new객체set, delete객체set 추가
        GO-->>-S: 
        S-->>-SM:
        SM-->>-GM:

        Note over GM: [4. RendererManager.Render 렌더 순회]

        Note over GM: [5. 생성/삭제 동기화 - SyncSet을 통한 객체매니저.동기화 함수<br>해당 매니저 set에서 추가 및 제외]

        Note over GM, GO: [6. Destroy - 메모리 참조 제거 ]
        rect rgb(200, 220, 255)
            Note right of GM: Destroy 해당 과정될 객체는 동기화(5)에서 과정에서<br>다른 매니저 Set에서 제외가 되었어야 함.
            GM->>+SM: ActiveScene.Destroy()
            SM->>+S: Destroy() - 
            S->>+GO: Destroy() - 기존 GameObjects 객체들 Set 순회 - Destroy 함수 호출
            Note right of GO: Destroy() - 컴포넌트의 멤버 객체가 가리키는 메모리 참조 정리
            GO-->>-S: 
            Note right of S: deleteGameObjects 객체들 Set 순회 - Destroy 함수 호출
            S->>+GO:
            Note right of GO: Destroy() - 컴포넌트의 멤버 객체가 가리키는 메모리 참조 정리
            GO-->>-S: 
            S-->>-SM:
            SM-->>-GM:
        end
    end

```

