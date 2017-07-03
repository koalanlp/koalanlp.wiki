## 실행하기
아래와 같이 서버를 정의합니다.
> __NOTE:__
> Scala만 지원합니다.

```scala
import kr.bydelta.koala.server._
import kr.bydelta.koala.kkma.{Dictionary, Parser, Tagger}

object KKMAServer extends Server{
  override val port: Int = 8080
  override def getTagger = new Tagger
  override def getParser = new Parser
  override val dict = Dictionary
}
```

KoalaNLP는, 개발자 여러분의 편의를 위해, `Server` Trait에 미리 `main`함수를 정의해 두었습니다.

따라서, `Server`를 상속받은 `object`는 실행이 가능합니다. SBT를 사용하면 아래와 같이 서비스 실행이 가능합니다.

```bash
sbt runMain KKMAServer
```

## 통신하기
통신은 다음의 3가지 Path로 이루어집니다.

| Path     | 지원 Method     | 요청 Body | 응답 Body     |  설명                 |
| -------- | -------------- | -------- | ------------- | -------------------- |
| `/tag`   | GET, POST, PUT | String   | Json Object<sup>4</sup> | 요청 본문에 전달된 문단에 품사를 답니다. |
| `/parse` | GET, POST, PUT | String   | Json Object<sup>4</sup> | 요청 본문에 전달된 문단의 각 문장마다 의존관계를 분석합니다. |
| `/dict`  | POST, PUT      | Json Array<sup>5</sup> | Json Object<sup>4</sup> | 주어진 사전을 사용자사전에 추가합니다. |

> <sup>주4</sup> 응답의 형태:
> ```javascript
> { "success": Boolean,     //성공여부,
>   "message": String,      //[실패시] 서버 메시지,
>   "data": [{              //[Tag, Parse의 경우만] 문장 Array
>     "words":[               //문장 1개의 어절 Array
>       {"word": String,    //어절 표면형
>        "in": [            //어절의 형태소 Array
>         {"morph": String, //형태소 표면형
>          "tag": String    //통합품사
>         }...],
>        "children": [      //[Parse의 경우만] 의존소 Array
>         {"rel": String,     //표준화된 의존관계
>          "rawRel": String,  //의존관계 원본
>          "childID": Int     //의존소 위치
>         }...]
>       }...
>     ],
>     "root": [             //[Parse의 경우만] 문장 Root의 의존소 Array
>       {"rel": String,       //표준화된 의존관계
>        "rawRel": String,    //의존관계 원본
>        "childID": Int       //의존소 위치
>       }...
>     ]
>   }...]
> }
> ```

> <sup>주5</sup> 사전의 형태:
> ```javascript
> [{"morph": String,   //형태소 표면형
>   "tag": String      //통합품사.
>  }...]
> ```