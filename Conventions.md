## branch
```
main - develop - feature/{name}
     - hotfix/{name}
```

<br/>

## commit
```
[#{issue_number}] {type}: {content}
```


| type     | desc                                          |
| -------- | --------------------------------------------- |
| feat     | 새로운 기능 추가                              |
| fix      | 버그 수정                                     |
| refactor | 리팩토링(모듈화, 파일 이름/변수 이름 수정 등) |
| docs     | 문서 수정                                     |
| test     | 테스트 코드                                   |
| chore    | 패키지 추가, 환경 파일 등                     |
| style    | UI 디자인 수정                                |


<br/>

## issue
```
함수 단위, 분기 처리 등 너무 잘개는 아니더라도 적당히
```

* DOCS 느낌으로 페이지 별 기능 리스트 이슈
* 기능별 이슈 => 담당 역할 배분 
* template
    * feature
      - 이슈 설명
      - 세부 리스트
      - 고민해볼 사항
    * bug
      * 버그 설명(재현법)
      * 예측했던 상황
      * 스크린샷
      * 발생한 환경(모바일 기종, 버전 등)



<br/>


## PR
```
[${type}/${branch-name}] ${title}
```
* 2명 이상 approve 해야 merge 가능
* 코드 리뷰 꼼꼼히
* template
    * 관련 이슈 연결
    * 변경/추가 사항, 자세한 설명
    * 그 외 그냥 하고 싶은 말
    * 최종 결과물 스크린샷

