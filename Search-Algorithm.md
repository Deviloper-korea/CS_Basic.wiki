#알고리즘
--

* 알고리즘은 문제를 해결하기 위해 구성된 순서화된 절차이다.
* 알고리즘은 다음의 조건을 만족해야 한다.
	* 0개 이상의 입력과 1개 이상의 출력이 있어야 한다.
	* 종료되어야 한다.
	* 모든 명령이 실행 가능해야 한다.
* 기초 알고리즘으로 다음과 같은 알고리즙이 있다.
	* 정력 알고리즘
	* 탐색 알고리즘
	
-

## 정렬(sort) 알고리즘
* 정렬(sort)이란 데이터를 일정한 규칙에 따라 재배열하는 것을 의미한다.
* 정렬의 대표적 두가지 정렬을 알아보자.
	* 선택 정렬
	* 삽입 정렬<br/>

-
### 선택 정렬

* 선택 정렬은 정렬되지 않은 데이터들에 대해 가장 작은 데이터를 찾아 가장 앞의 데이터와 교환해나가는 방식이다.<br/>
<br/>
1) 가장 작은 데이터인 1을 가장 앞에 위치한 15와 교환한다. 가장 작은 데이터가 가장 앞에 위치하게 된다.<br/>
![](<a href="http://tinypic.com?ref=6eoxhh" target="_blank"><img src="http://i64.tinypic.com/6eoxhh.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)

<br/>
2) 첫 번째 데이터를 제외한 나머지 데이터에서 가장 작은 데이터인 3을 두 번째 데이터인 11과 교환한다.<br/>
![](<a href="http://tinypic.com?ref=nfrzgg" target="_blank"><img src="http://i65.tinypic.com/nfrzgg.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)<br/>
3) 첫 번째, 두 번째 데이터를 제외한 나머지 데이터에서 가장 작은 데이터인 8을 세 번째 데이터인 15와 교환한다.<br/>
![](<a href="http://tinypic.com?ref=ei5c9l" target="_blank"><img src="http://i65.tinypic.com/ei5c9l.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)<br/>
4) 첫 번째, 두 번째, 세 번째 데이터를 제외한 나머지 데이터에서 가장 작은 데이터인 11을 네 번째 데이터인 11과 교환한다. 같은 데이터이므로 위치의 변화는 없다.<br/>
![](<a href="http://tinypic.com?ref=2rdgi2g" target="_blank"><img src="http://i65.tinypic.com/2rdgi2g.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)<br/>
5) 데이터들에 대한 정렬이 완료된다.<br/>
![](<a href="http://tinypic.com?ref=1oabdv" target="_blank"><img src="http://i67.tinypic.com/1oabdv.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)<br/>

-
### 삽입 정렬

* 삽입 정렬은 아직 정렬되지 않은 임의의 데이터를 이미 정렬된 부분의 적절한 위치에 삽입해 가며 정렬하는 방식이다. <br/>
<br/>
1) 두 번째 데이터 11과 바로 앞에 위치한 15의 크기를 비교한다. 두 번째 데이터가 작으므로 15를 한 칸 뒤로 보내고 11을 15 앞에 위치시킨다.<br/>
![](<a href="http://tinypic.com?ref=2hqry2h" target="_blank"><img src="http://i68.tinypic.com/2hqry2h.jpg" border="0" alt="Image and video hosting by TinyPic"></a>)<br/>
<a href="http://tinypic.com?ref=2hqry2h" target="_blank"><img src="http://i68.tinypic.com/2hqry2h.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

2)세 번째 데이터인 1과 앞에 위치한 11, 15의 크기를 비교한다. 1이 가장 작으므로 11과 15를 한 칸씩 뒤로 보내고 1을 가장 앞에 위치시킨다.<br/>
![](http://dbscthumb.phinf.naver.net/3523_000_1/20141020113523531_M6V2O4C1A.jpg/ka7_126_i3.jpg?type=w530_fst_n&wm=Y)<br/>

3) 네 번째 데이터인 3과 앞에 위치한 1, 11, 15의 크기를 비교한다. 3은 1보다 크고 11, 15보다 작으므로 11과 15를 한 칸씩 뒤로 보내고 3을 11 앞에 위치시킨다.<br/>
![](http://dbscthumb.phinf.naver.net/3523_000_1/20141020113523798_BZNDYJ33N.jpg/ka7_126_i4.jpg?type=w530_fst_n&wm=Y)<br/>

4) 마지막 데이터인 8과 앞에 위치한 1, 3, 11, 15의 크기를 비교한다. 1, 3보다 크고 11, 15보다 작으므로 11과 15를 한 칸씩 뒤로 보내고 8을 11 앞에 위치시킨다.<br/>
![](http://dbscthumb.phinf.naver.net/3523_000_1/20141020113525361_MLOJVSKVB.jpg/ka7_126_i5.jpg?type=w530_fst_n&wm=Y)<br/>

5) 데이터들에 대한 정렬이 완료된다.<br/>
![](http://dbscthumb.phinf.naver.net/3523_000_1/20141020113528710_2IH376YOB.jpg/ka7_126_i6.jpg?type=w255_fst_n&wm=Y)<br/>

-
