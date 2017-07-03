# 사용자 정의 사전 (User Dictionary Handling)
## 사전 등록
모든 품사 분석기는 사용자 정의 사전을 등록할 수 있습니다. 단, 트위터(OpenKoreanText)는 동사나 형용사와 같이, 어근에 어미가 붙어 활용되는 단어는 등록이 불가능합니다.

> __Note:__
> 사전에 등재되어도, 일부 라이브러리의 경우, 신규 추가된 단어의 우선순위가 낮아 적용되지 않을 수도 있습니다.

### Scala
```scala
/* 패키지 명: 한나눔(hnn), 코모란(kmr), 꼬꼬마(kkma), 은전한닢(eunjeon), 트위터(twt) */
// 예시에서는 한나눔 사전에 추가
import kr.bydelta.koala.hnn.Dictionary
import kr.bydelta.koala.POS

Dictionary.addUserDictionary(
  "설빙" -> POS.NNP, /* 고유명사 '설빙' 추가 */
  "구글하" -> POS.VV /* 동사 '구글하다' 추가 */
)
```

### Java
Java는 다음과 같습니다.
```java
import kr.bydelta.koala.hnn.JavaDictionary;
import kr.bydelta.koala.POS;
import kr.bydelta.koala.POS$.Value;
import java.util.LinkedList;

LinkedList<String> morphemes = new LinkedList<>();
LinkedList<POS$.Value> pos = new LinkedList<>();

morphemes.add("설빙");
pos.add(POS.NNP()); /* 고유명사 '설빙' 추가 */

morphemes.add("구글하");
pos.add(POS.VV()); /* 동사 '구글하다' 추가 */

JavaDictionary.addUserDictionary(morphems, pos);

// 또는, 아래와 같이 사용할 수 있습니다.
Dictionary.jAddUserDictionary(morphemes, pos);
```

## 다른 사전을 불러다가 추가하기
또한, 다른 사전의 항목을 불러올 수 있습니다. 이 기능은 타 사전의 항목들을 수집하여 다른 사전의 사용자 사전에 추가합니다.

### Scala
```scala
import kr.bydelta.koala.kkma.Dictionary
import kr.bydelta.koala.eunjeon.Dictionary
import kr.bydelta.koala.POS

eunjeon.Dictionary.importFrom(kkma.Dictionary, filter = POS.isNoun, fastAppend = false)
```
* `filter`는 사전에서 추가할 품사를 필터링하는 함수입니다.
* `fastAppend`가 `true`일 경우, 사전에 존재하는지의 여부를 검사하지 않습니다.
* 즉 위 코드에서는 `kkma.Dictionary`에서 체언을 수집하여 `eunjeon.Dictionary`에 있지 않은 대상만을 추가합니다.

# Java
Java는 아래와 같이 사용할 수 있습니다.
```java
import kr.bydelta.koala.kkma.JavaDictionary;
import kr.bydelta.koala.eunjeon.JavaDictionary;
import kr.bydelta.koala.POS;

// Java 8+, with lambda expression
eunjeon.JavaDictionary.get().importFrom(kkma.JavaDictionary.get(), 
    (POS$.Value p) -> POS.isNoun(p), false);
```
* 첫번째 인자는 불러올 사전입니다.
* 두번째 인자는 사전에서 추가할 품사를 필터링하는 함수입니다.
* 세번째 인자가 `true`일 경우, 사전에 존재하는지의 여부를 검사하지 않습니다.
* 즉 위 코드에서는 `kkma.Dictionary`에서 체언을 수집하여 `eunjeon.Dictionary`에 있지 않은 대상만을 추가합니다.

## 고유명사 학습
아래와 같이, 고유명사를 말뭉치로부터 학습할 수 있습니다.
> 고유명사가 아닌, 다른 품사의 자동학습기능은 아직 지원하지 않습니다.
> 또한, 이 기능은 Heuristic에 기반하여 완벽하지 않습니다.

### Scala
```scala
import kr.bydelta.koala.kkma.{Tagger, Dictionary}
import kr.bydelta.koala.util.BasicWordLearner

val corpora: Iterator[String] = ... /* 말뭉치 Text의 Iterator */
val learner = new BasicWordLearner(new Tagger, Dictionary)
/*
 * 최소 10번 반복등장하고, 서로 다른 조사가 최소 3개 이상 부착되어 활용된 단어를 학습합니다.
 */
learner.learn(corpora, minOccurrence = 10, minVariations = 3)
```

### Java
Java는 아래와 같습니다.
```java
import kr.bydelta.koala.kkma.Tagger
import kr.bydelta.koala.kkma.JavaDictionary
import kr.bydelta.koala.util.BasicWordLearner

Iterator<String> corpora = ... /* 말뭉치 Text의 Iterator */
BasicWordLearner learner = new BasicWordLearner(new Tagger, JavaDictionary.get()))
/*
 * 최소 10번 반복등장하고, 서로 다른 조사가 최소 3개 이상 부착되어 활용된 단어를 학습합니다.
 */
learner.learn(corpora, 10, 3)
```
