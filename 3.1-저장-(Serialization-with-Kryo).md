`koalanlp-kryo` 묶음이 필요합니다.

## 결과의 저장
### Scala
```scala
import kr.bydelta.koala.data.Sentence
import kr.bydelta.koala.kryo._
import com.twitter.chill.{Input, Output}
import java.io.{FileOutputStream, FileInputStream}  

/** ... Parsing ... **/
val file = new File("target.path")
val parsed = parser.parse(sent)
val kryo = KryoWrap.kryo

/** Procedure for Saving **/
val output = new Output(new FileOutputStream(file))
kryo.writeObject(output, parsed)
output.close()

/** Procedure for Loading **/
val input = new Input(new FileInputStream(file))
val sentence = kryo.readObject(input, classOf[Sentence])
input.close()
```

### Java
Java는 다음과 같습니다.
```java
import kr.bydelta.koala.data.Sentence;
import kr.bydelta.koala.kryo.*;
import com.twitter.chill.*;
import java.io.*;  

/* ... Parsing ... */
File file = new File("target.path");
Sentence parsed = parser.parse(sent);
Kryo kryo = KryoWrap.kryo();

/* Procedure for Saving */
Output output = new Output(new FileOutputStream(file));
kryo.writeObject(output, parsed);
output.close();

/* Procedure for Loading */
Input input = new Input(new FileInputStream(file));
Sentence sentence = kryo.readObject(input, classOf[Sentence]);
input.close();
```

## 사용자 사전의 저장
사용자정의 사전은 다음과 같이 저장합니다.

### Scala
```scala
import kr.bydelta.koala.kryo._
import kr.bydelta.koala.kkma.Dictionary

/** Save dictionary **/
Dictionary >> new File("dictionary.path")
/** The following is equivalent.
 Dictionary saveTo new File("dictionary.path")
 * Or you can write into an outputStream
 Dictionary >> outputStream
 **/
 
/** Load dictionary **/
Dictionary << new File("dictionary.path")
/** The following is equivalent.
 Dictionary readFrom new File("dictionary.path")
 * Or you can read from an inputStream
 Dictionary << inputStream
 **/
```

### Java
Java는 다음과 같습니다.
```java
import kr.bydelta.koala.kryo.DictionaryStream;
import kr.bydelta.koala.kkma.JavaDictionary;

DictionaryStream stream = 
  new DictionaryStream(JavaDictionary.get());

/* Save dictionary */
stream.saveTo(new File("dictionary.path"));
/* Or you can write into an outputStream
stream.saveTo(outputStream)
 */
 
/* Load dictionary */
stream.readFrom(new File("dictionary.path"))
/* Or you can read from an inputStream
stream.readFrom(inputStream)
 */
```