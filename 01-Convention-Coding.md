# 코딩 컨벤션

## 명확한 변수 명명하기

## bool 변수 명명 - is, has, can, isDone, canExit, should 접두사
```cs
// 기본값 0, false
// 부울변수 이름 부정으로 왠만하면 짓지 않는다. hasNot X
// 불변수로 할 때는 기본 상태에서 특수한 상황이 되어야 할 때를 기준으로 한다.


// is
// 일반적인 경우 : 살아있는 경우 - false
// 특수한 경우 : 죽은 경우 - true
// bool isDead; // 죽었냐? 
bool isPlayerDead; // 명확하게 해주는 게 좋음.

// 하지만
class Player
{
    private bool mIsDead; 
//
struct PlayerState
{
    public bool isDead; 
// 위 두 경우라면 isDead로 지어도 됨.

// is 이다.아니다. - 현재의 상태
// - isDead, isFull, isMoving
// - isSuccess
// can 가능 여부, 할수 있는가? - 능력/권한
// - canJump, canAttack
// has 가지고 있니? - 소유 여부 또는 과거의 사건
// - hasWeapon, hasJumped
// isDone 끝났니?
// canExit 나갔니?
// should 해야하는가?
```

## 컴파일 상수 - 대문자 스네이크 케이스
```cs
class Program
{
    // 놀이기구 탑승 가능 최소 연령
    // Amusement Rides(놀이기구 - RIDE)
    // Requirements(요건 - REQ)
    // Mininum(최소 - MIN)
    // Age(나이 - AGE)
    private const int RIDE_REQ_MIN_AGE = 18;
    
    static void Main()
    {
        // 원주율 - Math Pi
        const float MATH_PI = 3.1415;
    }
}
```

## 런타임 상수 - 일반적인 변수 명으로 짓기
```cs
struct Vector2D
{
    public readonly float x;
    public readonly float y;
}

struct Location
{
    public readonly Vector2D pos
}

class Dog
{
    private readonly int mAge;
    private readonly int mWeight;
}
```

## enum - E 접두사 파스칼 케이스
### enum 리터럴 멤버 - 파스칼 케이스
```cs
enum EGameDifficulty
{
    Peaceful,
    Easy,
    Normal,
    Hard
}
```


## 지역 변수 및 매개 변수 - 카멜 케이스
```cs
int AddTwoDogAge(int firstDogAge, int secondDogAge)
{
    int resultDogAge = firstDogAge + secondDogAge;
    
    return resultDogAge;
}
```

## 스태틱 변수 접두사 s - 카멜 케이스
```cs
static int sSquareWidth = 10;
static int sSquareHeight = 20;
```

## 배열 복수형으로 짓기
```cs
// 코딩 컨벤션 복수형
// moneys, fishs 
int[] studentScores;
```

## 구조체, 클래스, 메서드 - 파스칼 케이스
```cs
struct Vector2D
{
}

class Dog
{
    public void Bark()
    {
    }
}
```
### 메서드, 함수
#### 함수 호출 시 명명된 매개변수 - named parameter 사용
```cs
int AddTwoDogAge(int firstDogAge, int secondDogAge)

//
int twoDogAgeSum;
twoDogAgeSum = AddTwoDogAge(firstDogAge: 2, secondDogAge: 3);
```

### 구조체
#### 구조체 멤버 접근 지정자 전부 public - m 접두사 사용안함
```cs
struct Vector2D
{
    public float x;
    public float y;
}

struct Location
{
    public Vector2D pos;
}
```
### 클래스
#### 멤버 변수 - m 접두사 카멜 케이스
```cs
class Dog
{
    private mAge;
    private mWeight;
}
```


#### 클래스 내 멤버 순서 - 클래스 내의 데이터는 위에, 함수는 아래
```cs
public 상수
private 상수

public 멤버 변수

===================
private 멤버 변수
public 프로퍼티
===================

public 함수
private 함수
```


## 커스텀 타임을 만들 때마다 파일을 하나씩 만듬
```cs
// Program.cs
class Program

// Vector2D.cs
struct Vector2D

// Dog.cs
class Dog

// DogState.cs
enum DogState
```