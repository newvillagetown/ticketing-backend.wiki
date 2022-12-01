ORM이란? <br>
객체 관계 매핑은 데이터베이스와 객체 지향 프로그래밍 언어 간의 호환되지 않는 데이터를 변환하는 프로그래밍 기법이다. <br>
객체 지향 언어에서 사용할 수 있는 가상 객체 데이터베이스를 구축하는 방법이다. <br>




## Gorm 라이브러리 사용
선택 이유 : orm 라이브러리 중 가장 인기가 많고 문서가 잘되어 있다. 특별한 요구 사항이 없으면 대중적이고 문서 잘되어 있는 것을 선택하는 것이 좋다.
[공식 문서 링크](https://gorm.io/ko_KR/docs)


### GORM Conventions
GORM prefers convention over configuration. By default, GORM uses ID as primary key, pluralizes struct name to snake_cases as table name, snake_case as column name, and uses CreatedAt, UpdatedAt to track creating/updating time

If you follow the conventions adopted by GORM, you’ll need to write very little configuration/code. If convention doesn’t match your requirements, [GORM allows you to configure them](https://gorm.io/ko_KR/docs/conventions.html)




