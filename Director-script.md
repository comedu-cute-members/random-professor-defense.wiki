# 📜public class DirectorScript : MonoBehavior
게임을 감독하는 스크립트이다. 앱 시작 시 필요한 정보들을 불러오도록 감독하고, 그에 맞춰 `seonBae`와 `professor` 프리팹들을 만든다. 시너지 등의 정보를 계산하는 중간 통로 역할을 한다. 게임 종료 시 게임 데이터들을 저장한다.

## 📍Constants
- `SYNERGY_NUM = 10`
- `SEONBAE_NUM = 29`

## 📍Public Variable
|name|type|description|
|---|---|---|
|seonBae|*GameObject*|선배 프리팹 생성을 위해 가져왔다.|
|professor|*GameObject*|교수 프리팹 생성을 위해 가져왔다.|
|nGameLevel|*int*|게임 레벨(스테이지로 바꿀까 생각중)|

## 📍Functions (not public)
- `void Start()` : initializing과 데이터 로드를 지휘한다.
- `void Update()` : 아직 구상중. 게임상태와 준비상태에 따라 다른 기능 수행.

## 📍Public Functions
|name|return type|description|
|---|---|---|
|StartGame(int gameLevel)|*void*|게임 시작 순간 다른 기능 막기, 프리팹들에게 알리기|

### `public void StartGame()`  
게임 시작 순간 다른 기능 막기, 프리팹들에게 알리기  
|variable name|type|description|
|---|---|---|
|gameLevel|*int*|현재 스테이지를 뜻한다.|
