> 이 문서는 안드로이드 공식 문서 [Add repository and Manual DI](https://developer.android.com/codelabs/basic-android-kotlin-compose-add-repository?continue=https%3A%2F%2Fdeveloper.android.com%2Fcourses%2Fpathways%2Fandroid-basics-compose-unit-5-pathway-2%3Fhl%3Den%23codelab-https%3A%2F%2Fdeveloper.android.com%2Fcodelabs%2Fbasic-android-kotlin-compose-add-repository&hl=en#0)를 바탕으로 작성되었습니다.

## 🎀 Overview

- ViewModel에서 네트워크 호출의 문제점
  - 앱이 커지고, data source가 많아질수록 대응하기 어려움.
  - data layer를 도입하여 해결.

## 🎀 Seperate the UI layer and Data layer

#### UI 레이어와 Data 레이어를 분리해야 하는 이유

- 확장성, 견고성, 테스트 용이성 면에서 더 좋다.
- 여러 사람들이 작업할 때 서로 덜 영향

#### Data Layer는 무엇인가?

- 역할
  - business logic 구현
  - sourcing and saving data
  - Unidirectional Data Flow를 이용해서 UI Layer에 data 노출

- 다양한 데이터 소스들
  - network DB
  - local DB
  - file

- 데이터 소스가 여러 개인 경우의 Flow
  - 앱이 실행되면 먼저 첫번째 소스인 기기의 로컬데이터베이스에서 데이터 검색
  - 앱이 실행되는 동안 네트워크를 요청하여 최신 데이터를 가져옴

- 특징
  - seperation of concerns
    - 장점
      - 데이터 코드만 변경한 경우 UI는 변경되지 않는다는 것을 보장
      - 마찬가지로, UI 코드가 변경된 경우, 데이터 코드는 변경되지 않는다는 것을 보장.
    - UI Layer의 Concern
      - 제공된 데이터 표시
    - Data Layer의 Concern
      - 하나 이상의 저장소로 구성, 저장소는 0개 이상의 데이터 소스 포함.
      - 데이터 소스는 클래스에 캡슐화되고, Repository가 데이터 소스를 관리.
  - encapsulates
    - 내부 작동을 숨김
    - 인터페이스를 통해 상호작용

#### What is a repository?

- 데이터 노출
- 데이터 변경사항을 한 곳으로 일원화
- 여러 데이터 소스 간의 충돌 해결
- 앱의 나머지 부분에서 데이터 소스 추상화
- 비즈니스 로직 포함 

## 🎀 데이터 레이어 만들기
#### Repository 이름 지정 규칙
- `데이터 유형 + 저장소`
  - 예시: MarsPhotoRepository

#### 데이터 레이어 만들기
1. 인터페이스로 레포지토리 생성
2. 인터페이스에 네트워크를 호출하는 추상 함수 추가
```kotlin
interface MarsPhotosRepository {
  suspend fun getMarsPhotos(): List<MarsPhoto>
}
```

3. 추상 메서드를 구현하는 클래스 추가
```kotlin
class NetworkMarsPhotosRepository(): MarsPhotosRepository {

/**
/* MarsPhoto의 리스트를 가져오는 네트워크 요청.
/*
/* @ return MarsPhoto의 리스트를 반환함.
 */

  override suspend fun getMarsPhotos(): List<MarsPhoto> {
    return MarsApi.retrofitService.getPhotos() 
  }
}
```

4. ViewModel 수정
```kotlin
val marsPhotosRepository = NetworkMarsPhotosRepository()
val listResult = marsPhotosRepository.getMarsPhotos()
/*val listResult = MarsApi.retrofitService.getPhotos()*/
```
- listResult를 레포지토리의 함수를 이용해 초기화

#### 레포지토리 패턴을 통해서 어떤 점이 변화하였나?
- 데이터를 네트워크 응답을 통해서 받아오는 것이 아니라, Repository를 통해서 받아오는 것으로 변경되었다.
  - 데이터를 가져오는 코드와 ViewModel의 결합도 낮춤
  - getMarsPhotos()라는 함수가 있는 한 ViewModel과 Repository의 변경이 쉬워짐(서로 영향 적어짐)

## 🎀 Dependency injection
- dependency
  - A 클래스에서 B 클래스가 필요한 경우 A 클래스는 B 클래스에 종속되어있다고 한다.

- A 클래스가 B 클래스를 가져오는 방법
1. 객체를 인스턴스화
- 클래스와 객체 간의 긴밀한 결합 => 코드의 유연성이 떨어지고, 테스트가 어려워진다.
```kotlin
interface Engine {
    fun start()
}

class GasEngine : Engine {
    override fun start() {
        println("GasEngine started")
    }
}

class Car {
    private val engine = GasEngine()
    
    fun start() {
        engine.start()
    }
}

fun main() {
    val car = Car()
    car.start()
}
```
2. 필요한 객체를 인수로 전달
- 클래스가 더 이상 하나의 특정 객체에 하드코딩되지 않는다.
- 호출 코드를 수정할 필요 없이 객체의 구현을 변경할 수 있다. ex. GasEngine에서 ElectricEngine으로 바꾸고 싶은 경우

```kotlin
interface Engine {
    fun start()
}

class GasEngine : Engine {
    override fun start() {
        println("GasEngine started!")
    }
}

class Car(private val engine: Engine) {
    fun start() {
        engine.start()
    }
}

fun main() {
    val engine = GasEngine()
    val car = Car(engine)
    car.start()
}
```
- Dependency Injection
  - 위의 예제에서 **필요한 객체를 클래스의 인수로 전달**하는 경우 종속 항목 삽입`**Dependency Injection**`이라고 한다.
  - 장점
    - reusability: 코드가 특정 객체에 종속되지 않아 유연성이 높다.
    - Make refactoring easier: 코드의 한 부분을 리펙토링해도 다른 부분에 영향을 미치지 않는다.
    - Helps with testing: 테스트 중에 테스트 객체를 전달할 수 있다.
        - 테스트 예시
            - 네트워크 호출 시에 가짜 네트워크 요청을 한다.
            - ViewModel이 레포지토리 객체를 만드는 대신, 레포지토리를 선택하고 넘기는 방법을 택하는 것이 좋다.

- Application Container
    - Application Container를 구현하는 것으로 ViewModel에 레포지토리를 넘길 수 있다.
    - Application Container는 ViewModel에 저장소를 제공하는 역할을 한다.
    - 컨테이너는 앱에 필요한 dependency가 포함된 객체, 종속항목은 전체 애플리케이션에 걸쳐 사용된다.

#### 애플리케이션 컨테이너 만들기
1. 데이터 패키지에 코틀린 인터페이스 생성
2. 추상 속성 추가
3. 인터페이스 구현
4. MarsAPI를 옮겨옴
```kotlin
/* AppContainer.kt */

interface AppContainer {
    val marsPhotosRepository: MarsPhotosRepository
}

class DefaultAppContainer : AppContainer {
    private val BASE_URL = "/*Base Url 입력*/"
    
    private val retrofit: Retrofit = Retrofit.Builder()
        .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
        .baseUrl(BASE_URL)
        .build()

    private val retrofitService: MarsApiService by lazy {
        retrofit.create(MarsApiService::class.java)
    }

    override val marsPhotosRepository: MarsPhotosRepository by lazy {
        NetworkMarsPhotosRepository(retrofitService)
    }
}
```
```kotlin

/* NetworkMarsPhotosRepository.kt */

class NetworkMarsPhotosRepository (
    private val marsApiService: MarsApiService
) : MarsPhotosRepository {
    override suspend fun getMarsPhotos(): List<MarsPhoto> = marsApiService.getPhotos()
}
```

## 🎀 앱에 애플리케이션 컨테이너 연결
```kotlin
/* MarsPhotosApplication.kt */

class MarsPhotosApplication : Application() {
    lateinit var container: AppContainer
    override fun onCreate() {
        super.onCreate()
        container = DefaultAppContainer()
    }
}
```
```kotlin
/* Manifest.xml */

<application
   android:name=".MarsPhotosApplication"
   android:allowBackup="true"
...
</application>
```
## 🎀 ViewModel에 저장소 추가

1. ViewModel의 생성자 매개변수로 레포지토리 받기
```kotlin
/* MarsViewModel.kt */

class MarsViewModel(private val marsPhotosRepository: MarsPhotosRepository) : ViewModel() {

}
```
2. ViewModelProvider.Factory 객체 구현하기
- 이유 
  - Android 프레임워크는 생성 시 생성자의 ViewModel에서 값이 전달되는 것을 허용하지 않음.

- 팩토리 패턴
  - 객체를 만드는 데 사용되는 생성 패턴
  - 애플리케이션 컨테이너를 사용하여 레포지토리 검색 후 ViewModel 객체가 생성되면 저장소를 ViewModel에 전달

- 구현 상세
  - getMarsPhotos() 함수 아래에 컴패니언 객체의 코드 입력
  - 비용이 많이 드는 객체의 새 인스턴스를 만들 필요 없이 모두가 단일 객체 인스턴스를 사용할 수 있어 유용함.