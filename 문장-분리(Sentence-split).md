# 문장 분리
품사 태깅을 거치지 않은 문장 분리는, 한나눔과 트위터(OpenKoreanText) 분석기만 지원됩니다. 타 패키지의 경우 문장 분리 작업이 품사 태깅 이후에 이루어집니다.
> __NOTE:__
> * 긴 문단의 경우, 문장 분리를 한나눔 또는 트위터(OpenKoreanText)로 작업한 다음 각 문장별로 태깅하는 것을 권합니다.
> * 한나눔이 트위터(OpenKoreanText)보다 문장분리가 정확하지만, 반대로 무겁습니다.

## Scala
```scala
/* 패키지 명: 한나눔(hnn), 트위터(twt) */
// 예시에서는 트위터 문장 분리기 활용
import kr.bydelta.koala.twt.SentenceSplitter

val sentSplit = new SentenceSplitter
val paragraph = "누군가가 말했다. Python에는 KoNLPy가 있다. Scala는 KoalaNLP가 있었다."
val sentences: Seq[String] = sentSplit.sentences(paragraph)
```

## Java
Java는 다음과 같습니다.
```java
import kr.bydelta.koala.twt.SentenceSplitter;
import java.util.List;

SentenceSplitter sentSplit = new SentenceSplitter();
String paragraph = "누군가가 말했다. Python에는 KoNLPy가 있다. Java는 KoalaNLP가 있었다.";
List<String> sentences = sentSplit.jSentences(paragraph);
```