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
  - Unidirectional Data Flow를 이용해서 data 노출

- 다양한 데이터 소스들
  - network DB
  - local DB
  - file

- 장점
  - seperation of concerns
    - 데이터 코드만 변경한 경우 UI는 변경되지 않는다는 것을 보장
    - 마찬가지로, UI 코드가 변경된 경우, 데이터 코드는 변경되지 않는다는 것을 보장.
  - encapsulates
    - 내부 작동을 숨김
    - 인터페이스를 통해 상호작용

- 레포지토리에는 데이터 소스가 담겨있다.
- 한 레포지토리에 한 데이터 소스만
  - network DB가 데이터 소스인 레포지토리는 API에 네트워크 요청을 보내면 모든 작업이 끝난다.
- 데이터 소스가 많아지거나, 한 데이터 소스의 코드가 복잡해지면, 데이터 소스의 책임은 data source class로 분산되고, 레포지토리의 역할은 모든 데이터 소스를 관리하는 것이 된다. 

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
  override suspend fun getMarsPhotos(): List<MarsPhoto> {
    return MarsApi.retrofitService.getPhotos()
  }
}
```

4. ViewModel 수정
```kotlin
fun getMarsPhotos() {
        viewModelScope.launch {
            marsUiState = MarsUiState.Loading
            marsUiState = try {
                val listResult = marsPhotosRepository.getMarsPhotos()
                MarsUiState.Success(
                    "Success: ${listResult.size} Mars photos retrieved"
                )
            } catch (e: IOException) {
                MarsUiState.Error
            } catch (e: HttpException) {
                MarsUiState.Error
            }
        }
    }
```
- listResult를 레포지토리의 함수를 이용해 초기화