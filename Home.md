* 다익스트라

  https://codingnojam.tistory.com/46

* 벨만포드

  https://loosie.tistory.com/162

* 플로이드 워셜 

  https://sskl660.tistory.com/61

* 슬라이딩윈도우 투포인터

  https://blog.naver.com/hoo3164/222672446138

* 크루스칼MST

  https://blog.naver.com/ssarang8649/221038259400

* 위상정렬

  https://blog.naver.com/ssarang8649/220988436553

* 인덱스트리

  https://blog.naver.com/sr4/222412087977

  https://blog.naver.com/PostView.nhn?blogId=sweetgirl0111&logNo=222276677369&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView

  https://code0xff.tistory.com/49

* LCA

  https://github.com/newaccgec/sw

* 파라메트릭 서치

  https://9327144.tistory.com/entry/%ED%8C%8C%EB%9D%BC%EB%A9%94%ED%8A%B8%EB%A6%AD-%EC%84%9C%EC%B9%98Parametric-Search

  https://wisdomtic.cf/81

  https://tylee82.tistory.com/296



* 이진탐색

  https://minhamina.tistory.com/127

* LCA 최소공통조상

  https://velog.io/@lre12/LCA-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98Lowest-Common-Ancestor

* 로워바운드 (이상), 어퍼바운드 (초과)

  https://velog.io/@lre12/Lower-Bound-Upper-Bound

  https://velog.io/@junhok82/lowerbound-upperbound

  https://hee96-story.tistory.com/80

* Comparator
  
  https://gmlwjd9405.github.io/2018/09/06/java-comparable-and-comparator.html)

  https://broduck.tistory.com/5

* Java 중복제거

  https://selfinvestfriends.tistory.com/22

  public static List<String> getDistinctHashSet(List<String> originList) 

  {

        List<String> resultList = new ArrayList<String>();

        HashSet<String> distinctData = new HashSet<String>(originList);

        resultList = new ArrayList<String>(distinctData);

        return resultList;
    }



* 시간계산

    	long beforeTime = System.currentTimeMillis();

        long afterTime = System.currentTimeMillis(); // 코드 실행 후에 시간 받아오기

        double secDiffTime = (afterTime - beforeTime) / 1000.0; //두 시간에 차 계산

        System.out.println("Running Time : " + secDiffTime + "초");        
  

* HashMap, HashSet 간략 정리

  https://soft91.tistory.com/16

  https://wonyoung2.tistory.com/678

* 커스텀 클래스 중복제거

  https://zero-iron.tistory.com/44

* lis
            // int idx = 0;
            for(int i=0 ; i<N ; i++) 
            {
            	if(idx ==0 || lis[idx-1] < A[i])
            		lis[idx++] = A[i];
            	else
            	{
            		//tmp = Arrays.binarySearch(lis, 0,idx,A[i]);
            		//lis[tmp < 0 ? -tmp -1:tmp] = A[i];

            		tmp = LowerBound(0, idx, A[i], lis);
            		lis[tmp] = A[i];
            	}
            }
--------------------------------------------------------------------------------------------------
* 미출제


* 단절점

  https://loosie.tistory.com/m/594

  https://platform.samsungcic.com/#/contents/home/CONT2021021915521671

* 단절선

  https://loosie.tistory.com/757
***

