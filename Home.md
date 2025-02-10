Welcome to the 42-ascension wiki!

Tip)
1. wiki 페이지에 대한 링크는 대괄호 2개를 겹쳐서 생성할 수 있습니다.
2. wiki 공간도 git repository로 취급되어 pull하여 작업하는 것도 가능합니다 (페이지 우측 하단 참조).

wiki 규칙!!

1. wiki 페이지를 새로 작성할 때마다 하단에 위치한 본인의 목차에 링크를 기재해주세요 ex) sihong이 TDZ 페이지를 만들었다 -> sihong 아래에 TDZ 문서 링크 생성.

reference - 모두 함께 보면 좋을 것 같은 링크를 기재해주세요.
- [웹 프로그래밍 튜토리얼](https://poiemaweb.com/)
- [progit.pdf](https://github.com/user-attachments/files/18418458/progit.pdf)

---

# ska

[개인 노션 공유 페이지](https://lean-heat-882.notion.site/17b17e351b3b80c785a7dfa39e367320?v=17b17e351b3b80cdbcfd000ca97270c3)

- [Git rebase](https://lean-heat-882.notion.site/Git-Rebase-17d17e351b3b805db83bcee571369fe8)
- [Git flow](https://lean-heat-882.notion.site/Git-flow-17b17e351b3b80cda01dda10b1d37f52)
- [GDPR Compliance](https://lean-heat-882.notion.site/GDPR-Compliance-17b17e351b3b80e28d49d85ae08b770a)
- [HashCorp Vault](https://lean-heat-882.notion.site/HashCorp-Vault-17b17e351b3b809d9d36dafbb5862356)
- [ModSecurity](https://lean-heat-882.notion.site/ModSecurity-17b17e351b3b801890d3f65e0f8da2fb)
- [WAF](https://lean-heat-882.notion.site/WAF-17b17e351b3b8081a19ceb63e6b0b4e4)
- [Endpoint](https://lean-heat-882.notion.site/Endpoint-17c17e351b3b802c8d1afdf2dd9c338a)


# sihong

_프론트엔드 페이지 흐름도_

![page flow excalidraw](https://github.com/user-attachments/assets/c7a5f1e4-a391-405a-be07-d799ad960cff)

_(프론트엔드 기준)꼭 봐야 하는 문서_

- [모듈.pdf](https://github.com/user-attachments/files/18469030/default.pdf)
- [프로미스.pdf](https://github.com/user-attachments/files/18469032/default.pdf)
- [Ajax.pdf](https://github.com/user-attachments/files/18469033/Ajax.pdf)
- [async await.pdf](https://github.com/user-attachments/files/18469034/async.await.pdf)
- [fetch.pdf](https://github.com/user-attachments/files/18469035/fetch.pdf)
- [JavaScript 기초.pdf](https://github.com/user-attachments/files/18469036/JavaScript.pdf)
- [JSON.pdf](https://github.com/user-attachments/files/18469037/JSON.pdf)
- [REST API.pdf](https://github.com/user-attachments/files/18469039/REST.API.pdf)

_알면 좋은 것들_

- [디스트럭처링.pdf](https://github.com/user-attachments/files/18469029/default.pdf)
- [TDZ.pdf](https://github.com/user-attachments/files/18469040/TDZ.pdf)

_시간 남으면 보세요_

- [npm.pdf](https://github.com/user-attachments/files/18469038/npm.pdf)
- [XMLHttpRequest.pdf](https://github.com/user-attachments/files/18469028/XMLHttpRequest.pdf)
- [제너레이터.pdf](https://github.com/user-attachments/files/18469031/default.pdf)


# choolee
- 대시보드 API 명세서
```
{
	"user_session" : {
		"user_stats": { //유저 섹터, 일반적으로 표현할 데이터
			"user_name" : "choolee", //유저 이름
	        "total_games": 50 //유저의 총 게임 횟수
	    },
	    "user_win_rate": { //유저 섹터, 도넛 그래프, 유저 현재 승률을 표현할 데이터
	        "wins": 30, //유저의 이긴 횟수
	        "losses": 20 //유저의 진 횟수
	    },
	    "win_rate_trend": { //유저 섹터, 라인 그래프, 유저 승률 변화량을 나타낼 데이터,1등 유저 승률 변화량과 비교 (최대 5개)
	        "current_user": [0.6, 0.58, 0.57, 0.55, 0.53], //n-4게임 승률, n-3게임 승률, n-2게임 승률, n-1게임 승률, n게임 승률, 5번의 경기가 안 되었을 경우 0으로 채움
	        "top_user": [0.75, 0.74, 0.73, 0.72, 0.71] // 1등 유저 케이스
            },
            "total_game_time": { //유저 섹터, 수평 바 그래프, 총 게임 시간과 해당 유저의 총 게임 시간 (초단위)
		"user_total_time": 14.8, //해당 유저의 총 게임 시간
	        "avg_total_time": 15.2 //모든 유저의 총 게임 시간의 평균
	    },
	    "recent_user_matches": [ //유저 섹터, 아코디언, 들어갈 데이터 (최대 10개, 최근 것 기준으로)
	        {
	            "user_name": "Alice", //유저 이름
	            "opponent_name": "Bob", //상대방 이름
	            "win" : true, //이겼는지 졌는지, 이기면 1, 지면 0
	            "user_score": 11, //유저 스코어
	            "opponent_score": 9, //상대방 스코어
	            "game_time" : 240 //해당 게임 시간 (초단위)
	        },
	        {
	            "user_name": "Alice",
	            "opponent_name": "Charlie",
	            "win" : false,
	            "user_score": 8,
	            "opponent_score": 11,
	            "game_time" : 240 
	        }
	    ],
	},
	"game_session" : {
		"top_5_winners": [ //게임 섹터, 폴라 그래프, 상위 5명의 승리 횟수
	        {
	            "user_name": "Charlie", //1등 유저의 이름
	            "win_count": 45 //1등 유저의 승리 횟수
	        },
	        {
	            "user_name": "Alice", //2등 유저의 이름
	            "win_count": 30 //2등 유저의 승리 횟수
	        },
	        {
	            "user_name": "Bob",
	            "win_count": 25
	        },
	        {
	            "user_name": "David",
	            "win_count": 20
	        },
	        {
	            "user_name": "Eve",
	            "win_count": 15
	        }
	    ],
	    "top_5_game_time": [ //게임 섹터, 바 그래프, 상위 5명의 총 게임 시간 (초 단위)
	        {
	            "user_name": "Charlie", //1등 유저
	            "game_time": 16.5 //1등 유저의 총 게임 시간
	        },
	        {
	            "user_name": "Alice",
	            "game_time": 15.0
	        },
	        {
	            "user_name": "Bob",
	            "game_time": 14.3
	        },
	        {
	            "user_name": "David",
	            "game_time": 13.8
	        },
	        {
	            "user_name": "Eve",
	            "game_time": 13.5
	        }
	    ],
	    "recent_matches": [ //게임 섹터, 아코디언, 들어갈 데이터 (최대 10개, 최근 것 기준으로)
	        {
		        "winner_name": "David", //이긴 유저 이름
	            "loser_name" : "Eve", //진 유저 이름
	            "winner_score" : 5, //이긴 유저 스코어
	            "loser_score" : 2, //진 유저 스코어
	            "match_playtime" : 240 //해당 게임 시간
	        },
	        {
	            "winner_name": "Frank",
	            "loser_name" : "Grace",
	            "winner_score" : 5,
	            "loser_score" : 2,
	            "match_playtime" : 240
	        }
	    ],
	}
}
```

# daeha
- [socket.io](https://haddol7.notion.site/Socket-io-17abcc141867801082cdeabf0d6e1149)

# chansjeo
- [django](https://lean-taurus-898.notion.site/django-179b55cd0b0e8021984ad083702192b0?pvs=4)
- [USER-ENDPOINT](https://lean-taurus-898.notion.site/USER-Endpoint-190b55cd0b0e8008a26fdf5ab8d1b697?pvs=4)