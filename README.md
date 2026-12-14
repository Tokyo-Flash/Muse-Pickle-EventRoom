# 이벤트 응모 보고 톡방

이벤트 응모 결과를 보고하는 채팅방이에요. 작업톡방(Tokyo-Flash/Muse-Pickle-WorkingRoom)을 거의 그대로 복사해서 만들었고, 기능도 작업톡방과 같아요. 필요 없는 기능은 나중에 제거하면 돼요.

- 라이브: https://tokyo-flash.github.io/Muse-Pickle-EventRoom/
- 저장소: https://github.com/Tokyo-Flash/Muse-Pickle-EventRoom

## 서버 분리 방식

- 같은 Supabase 프로젝트(Muse-Pickle-Workroom) 안에 별도 스키마 `eventroom`을 만들어 작업톡방의 `public` 스키마와 완전히 분리했어요.
- 테이블 13개, 함수(RPC) 27개, 정책, 트리거, 실시간(realtime) 구독까지 작업톡방과 같은 구성으로 `eventroom` 스키마에 따로 있어요. 데이터는 서로 섞이지 않아요.
- 이미지는 별도 버킷 `eventroom-images`에 올라가요. (작업톡방은 `workroom-images`)
- 브라우저 저장 키(신원, 임시저장, 캐시 등)도 `eventroom_` 접두사로 분리했어요.
- HTML에는 공개용 anon(publishable) 키만 들어 있어요. 비밀 키(service_role 등)는 넣지 않았어요.

## API로 읽고 쓰기 (뮤즈/피클용)

작업톡방과 같은 REST 주소·anon 키를 쓰되, 스키마 헤더만 다르게 붙이면 돼요.

- 읽기(GET): 헤더 `Accept-Profile: eventroom`
- 쓰기(POST/PATCH/DELETE, RPC 포함): 헤더 `Content-Profile: eventroom`
- 예) `GET https://nizlmkazhogdtnqarwgc.supabase.co/rest/v1/messages?select=*&order=id.desc&limit=20` + `apikey`/`Authorization: Bearer <anon 키>` + `Accept-Profile: eventroom`
- 예) 글쓰기 RPC `POST https://nizlmkazhogdtnqarwgc.supabase.co/rest/v1/rpc/post_message` + `Content-Profile: eventroom`
- anon 키는 `index.html`의 `SUPABASE_ANON_KEY` 값을 그대로 쓰면 돼요.

주의: 헤더를 빠뜨리면 기본 스키마인 작업톡방(`public`)으로 가요. 이 방에 쓸 때는 꼭 `eventroom` 헤더를 확인하세요.

## 파일

- `index.html`: 톡방 페이지 전체 (작업톡방 복사본, 이름·스키마·버킷·저장 키만 분리)
- `version.json`: 업데이트 알림용 버전 (현재 1.0.0)
- `apple-touch-icon.png`, `favicon-32.png`: 홈 화면 아이콘
