# 🧊 우리집 냉장고 파먹기 (v7)

**부부가 실시간으로 함께 쓰는 냉장고 재고·소비기한·레시피·장보기 PWA**입니다. 냉장·냉동·실온 칸별로 식재료의 수량/상태와 소비기한을 관리하면 남은 날짜에 따라 `D-2 긴급`·`D-5 임박`·`기한지남` 배지로 알려 주고, 지금 있는 재료로 만들 수 있는 **레시피 45종**(찌개·국·볶음·덮밥·면·전·간식)을 부족한 재료와 함께 추천합니다. 장보기 탭에서 체크한 품목은 냉장고로 한 번에 입고할 수 있고, 영수증·카메라 사진으로 품목과 보관 위치(냉장/냉동/실온)를 인식해 일괄 등록할 수도 있습니다. 단일 `index.html`과 `manifest.webmanifest`·`sw.js`·`icon.svg`로만 구성된 정적 사이트라 아이폰/안드로이드 홈 화면에 설치해 앱처럼 쓸 수 있으며, 데이터는 브라우저 `localStorage`에 저장된 뒤 아래의 Firebase로 두 사람 폰이 동기화됩니다.

## 📡 Firebase Realtime Database 실시간 공유

`실시간 공유` 탭에 **우리집 공유 번호**(예: `WOORI-1234`)와 **Firebase Realtime Database URL**(`https://xxx-default-rtdb.asia-southeast1.firebasedatabase.app`)을 입력하고 `공유 번호로 실시간 연결하기`를 누르면 연결됩니다. 한쪽 폰에서 먼저 연결한 뒤 `📲 배우자 폰 1회 연결용 초대 링크 복사`로 만든 링크를 배우자 폰에서 한 번만 열면, 이후에는 같은 공유 번호로 자동 연결되어 수정 내용이 실시간으로 반영됩니다. 데이터는 `{DB URL}/rooms/{공유 번호}.json` 한 경로에 `{ version, updatedAt, lastDevice, items[], shopping[] }` 형태로 저장되고(`items`의 각 항목은 `name·loc·mode·qty·unit·status·expiry`), 양쪽에서 고친 경우 `updatedAt`이 더 새로운 데이터가 남습니다. 실시간 동기화는 Firebase의 REST 스트리밍(EventSource)을 쓰므로, Firebase 콘솔에서 Realtime Database를 만든 뒤 Rules가 읽기/쓰기를 막지 않도록 확인해 주세요. 공유 번호만 알면 누구나 접근할 수 있으니 추측하기 어려운 번호를 쓰고, 필요하면 보안 규칙으로 접근을 제한하는 것이 좋습니다(기기를 바꾸거나 대비할 때는 `🛡️ 데이터 영구 백업 및 복원`의 백업 코드를 이용하세요).

## 🤖 Gemini 영수증·카메라 인식 설정 & 주소

영수증 냉장/냉동 분류와 식재료·밀키트·냉동나물 인식은 Google Gemini API를 사용합니다. `실시간 공유` 탭 아래 **Gemini API 키**(Google AI Studio에서 발급)를 넣고 모델(`gemini-2.5-flash` 권장 또는 `gemini-2.0-flash`)을 선택해 `💾 AI 인식 설정 저장`을 누르면 바로 동작합니다. 키는 그 브라우저의 `localStorage`에만 저장되고 Firebase로 동기화되지 않으므로 두 사람 폰에서 각각 입력해야 하며, 키가 없어도 직접 입력·수정 후 일괄 입고는 그대로 됩니다. 이 앱은 서버 없이 브라우저에서 Gemini를 직접 호출하므로 키가 기기에 남습니다 — 저장소나 코드에 키를 올리지 말고, 노출이 의심되면 Google AI Studio에서 즉시 폐기·재발급하고 가능하면 API 키에 사용 제한을 걸어 두세요. 앱 주소는 **https://rlaeorhs1109-design.github.io/fridge-app/** 이며, `main` 브랜치에 푸시하면 GitHub Pages에 그대로 반영됩니다.
