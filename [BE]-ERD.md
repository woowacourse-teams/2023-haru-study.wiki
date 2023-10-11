<img width="958" alt="image" src="https://github.com/woowacourse-teams/2023-haru-study/assets/77962265/f51103c4-694e-4b17-a4ee-53445fdab5d9">

[issue 75](https://github.com/woowacourse-teams/2023-haru-study/issues/75)  
[issue 328](https://github.com/woowacourse-teams/2023-haru-study/issues/328)  
[issue 387](https://github.com/woowacourse-teams/2023-haru-study/issues/387)

```sql
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table study {
  id bigint [primary key]
  name varchar(255)
  total_cycle int
  time_per_cycle int
  current_cycle int
  step enum
  created_date datetime(6)
  last_modified_date datetime(6)
}

Table participant_code {
  id bigint [primary key]
  code varchar(255)
  study_id bigint
  created_date datetime(6)
  last_modified_date datetime(6)
}

Table content {
  id bigint [primary key]
  participant_id bigint
  cycle int
  plan text
  retrospect text
  created_date datetime(6)
  last_modified_date datetime(6)
}

Table member {
  id bigint [primary key]
  name varchar(255)
  email varchar(255)
  image_url varchar(255)
  login_type enum('GUEST','GOOGLE', 'KAKAO')
  created_date datetime(6)
  last_modified_date datetime(6)
}

Table refresh_token {
  id bigint [primary key]
  member_id bigint
  UUID binary(16)
  expire_date datetime(6)
  created_date datetime(6)
  last_modified_date datetime(6)
}

Table participant {
  id bigint [primary key]
  study_id bigint
  member_id bigint
  nickname varchar(255)
  is_host tinyint(1)
  created_date datetime(6)
  last_modified_date datetime(6)
}

Ref FK_PARTICIPANT_CODE_STUDY: participant_code.study_id - study.id
Ref FK_PARTICIPANT_STUDY: participant.study_id > study.id
Ref FK_PARTICIPANT_MEMBER: participant.member_id > member.id
Ref FK_CONTENT_PARTICIPANT: participant.id < content.participant_id
Ref FK_REFRESH_TOKEN_MEMBER: member.id - refresh_token.member_id

```