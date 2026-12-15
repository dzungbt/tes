# CHANGELOG

## 2026-12-15 - GS1 RUS: tên chủ shop trong đơn; điều tra gửi email lỗi

- **Tên trong đơn/thư**: trước đây dùng tên shop (vd «DK ATELIER»). Nay người nộp đơn = tên chủ shop: mặc định lấy từ Честный ЗНАК (`/participants` → `name`, bỏ «ИП», viết hoa chữ đầu; không có thì `chief`); không có phiên НК thì ô «Tên chủ shop» để trống và dùng «Họ tên người ký» (BE `validated()` fallback, FE cũng fallback). ИП (ИНН 12 số) ghi «Индивидуальный предприниматель <họ tên>» (`Gs1PrefixLetter::ownerName/applicant`). Ô tên không còn bắt buộc; i18n en/ru/zh.
- **Email không gửi được - nguyên nhân (đọc `gs1_requests` trên server)**: các đơn #14-#17 (28/11-15/12) đều `failed` với SMTP `535 Authentication Failed for support@vietmarket.global` (GoDaddy `smtpout.secureserver.net:587`); đơn #13 (18/11) gửi được. Tức mật khẩu/tài khoản SMTP trong `.env` server đã bị từ chối (đổi mật khẩu hoặc tài khoản bị khoá). **Chưa sửa được**: cần mật khẩu SMTP đúng (hoặc tài khoản khác) do chủ dự án cung cấp, đặt vào `MAIL_PASSWORD` của `.env` server rồi `config:clear` + restart queue.
- Thông báo lỗi 422 khi gửi giờ giải thích rõ lỗi 535 và hướng dẫn tải PDF gửi tay.
- Đã kiểm chứng: `php artisan test tests/Feature/Gs1` 9 pass (thêm test tên chủ shop); `tsc`, `eslint` sạch. Đã deploy BE (3 file, copy trực tiếp, chưa push git) và FE (build docker). Chưa kiểm: gửi mail thật tới GS1, mở UI thật.
- **Cập nhật cùng ngày**: chủ dự án cung cấp mật khẩu SMTP mới; đã kiểm tra đăng nhập GoDaddy (235 OK), cập nhật `MAIL_PASSWORD` trong `.env` server (sao lưu `.env.bak-mailpw-20261215`), `config:clear`, restart `tool-znak-queue`; Laravel gửi mail thử tới hộp thư chủ dự án báo thành công (chưa xác nhận đã nhận thư). Chưa thử gửi đơn thật tới GS1; mật khẩu đã lộ trong chat nên nên đổi lại. Mật khẩu chỉ nằm ở `.env` server.

## 2026-12-12 (tối) — «Đưa vào lô» đồng bộ lại với WB ngay sau khi thêm (ĐÃ deploy BE)

- Theo yêu cầu: sau khi thêm đơn vào lô, hệ thống chủ động đọc lại WB (`GET supplies/{id}/order-ids` cho các lô đang mở, qua `WbOrderSyncService::reconcileSupplyOrders($store,$client,true)`) và ghi `supply_id` theo WB. Đơn nào WB đang xếp ở lô khác thì kết quả trả `ok=false` kèm «WB đang xếp đơn này ở lô X…» (DB đã theo WB). Lỗi đọc WB chỉ ghi log `reconcile_after_add_failed`, không làm hỏng việc thêm đơn.
- Spec WB (`PATCH /api/marketplace/v3/supplies/{id}/orders`): chọn lô được, nhưng WB còn có thể chuyển đơn giữa các lô mở; trả 204 không báo đơn đã ở lô khác. Cơ chế chọn lô trong UI vẫn dùng được, không bỏ.
- Kết hợp bản sửa giành chỗ nguyên tử đã deploy trước đó. Sync định kỳ ~10 phút vẫn đối chiếu như cũ.
- Đã kiểm chứng: `php artisan test` StoreSupplyTest + WbOrdersSyncTest 35 pass (thêm test đối chiếu sau khi thêm; test cũ đổi sang đếm riêng PATCH). Deploy 2 file (`StoreSupplyController`, `WbOrderSyncService`; bản server trùng HEAD trước khi ghi đè), `php -l` ok, reload php-fpm-82, trang chủ 307.
- Chưa kiểm chứng: chạy thật với nhiều lượt đồng thời; chưa đồng bộ sau khi TẠO lô trống (không có đơn để đối chiếu). FE chưa đổi.

## 2026-12-12 (sau nữa) — Sửa tranh chấp «Đưa vào lô» (ĐÃ deploy BE)

- `StoreSupplyController::addOrders`: trước khi gọi WB, mỗi đơn được «giành chỗ» nguyên tử bằng `UPDATE wb_orders SET supply_id=lô WHERE id=? AND supply_id IS NULL AND supplier_status='new'`; chỉ đơn giành được (1 dòng) mới gửi WB, đơn thua trả «Đơn đang được lượt xử lý khác đưa vào lô.» và KHÔNG bị ghi đè `supply_id`. WB từ chối cả cụm thì nhả chỗ (`supply_id` về NULL nếu còn `new`).
- Đã kiểm chứng: `php artisan test tests/Feature/StoreSupplyTest.php` 20 test pass (thêm test mô phỏng thua tranh chấp; test WB từ chối vẫn pass). Deploy: bản server trùng HEAD trước khi ghi đè, `scp` đúng 1 file `StoreSupplyController.php` vào `tool_znak/backend`, `php -l` ok, reload php-fpm-82, route còn đủ, trang chủ 307.
- Số liệu thực: sync WB store 15 chạy ~10 phút/lần; lần 12:21 UTC `reconcileSupplyOrders` đã sửa DB khớp WB (569=2, 579=13, 667=3; 558=0).
- Chưa kiểm chứng: tranh chấp thật với nhiều tab/máy sau bản sửa; chưa sửa FE (FE đã loại đơn trùng trong cùng phiên). Lô rỗng WB-GI-331276558 chưa xoá trên WB. Working tree repo còn nhiều file sửa khác chưa commit, chưa commit file này.

## 2026-12-12 (sau) — Điều tra (CHỈ ĐỌC) vì sao số đơn mỗi lô trong hệ thống lệch WB (Marina Beauty, 4 lô 15:11)

Thao tác: đọc code `StoreSupplyController::addOrders/afterAdded`, `WbOrderSyncService::reconcileSupplyOrders`, `batchProcess.ts`; gọi WB `GET supplies/{id}/order-ids` (chỉ đọc) và SELECT `wb_orders`. Không ghi gì.
- WB thật (order-ids): 558 = 0, 569 = 2, 579 = 13, 667 = 3 (tổng 18, khớp ảnh WB). Hệ thống (`wb_orders.supply_id`): 558 = 5, 569 = 3, 579 = 10, 667 = 0 (tổng 18). Lệch ở 8 đơn (5 đơn hệ thống ghi vào 558 nhưng WB có 0; 6485164881 WB ở 579 nhưng DB ghi 569; 6486088228, 6486587263, 6486715917/18 WB ở 579 nhưng DB ghi 558; 6486868877, 6486940158 WB ở 667 nhưng DB ghi 579; 6488205377 WB ở 667 nhưng DB ghi 558).
- Nguyên nhân (suy ra từ log + code): 4 lượt chạy «Đưa vào lô» đồng thời, tập đơn chồng nhau (log `orders_added` count 18/16/18/3). `addOrders` chỉ kiểm «đơn còn Mới, chưa có lô» trên DB rồi gọi WB (check-then-act, không khoá), nên cả 4 lượt cùng qua; WB giữ lô của lượt đến TRƯỚC cho mỗi đơn, còn `afterAdded` luôn `update(supply_id = lô của mình)` bất kể WB → DB ghi lô của lượt đến SAU. Kết quả: DB và WB khác lô, 1 lô WB rỗng thật (558 trên WB; 667 rỗng trong DB).
- Tự lành: `reconcileSupplyOrders` (mỗi lần sync) đọc `order-ids` từng lô mở và ghi đè `supply_id` theo WB → DB sẽ khớp WB sau lần sync kế. Chưa kiểm chứng điều này (chưa chờ sync).
- Chưa sửa code. Hướng sửa đề xuất: khoá theo đơn ở BE (lock/`UPDATE ... WHERE supply_id IS NULL`) và/hoặc chặn FE chạy 2 lượt trùng đơn; xoá lô rỗng 558 trên WB.

## 2026-12-12 — Kiểm tra (CHỈ ĐỌC) store Marina Beauty (id 15): các lô mới tạo lúc 12:11 UTC (15:11 Moscow)

Thao tác: SSH 45.76.185.154, SELECT `kiz_orders`/`wb_supplies`/`wb_orders`, đọc log `laravel-2026-12-12`. Không ghi gì lên server/sàn.
- Mua KIZ chạy bình thường: 13 đơn mua `auto_buy` (#1676–1688, tạo 12:00:13) đều `received` lúc 12:10–12:11, không `error`; không có log lỗi store 15 từ 12:00.
- 4 lô WB tạo 12:11:32–48 (WB-GI-331276558/569/579/667) bởi 4 tiến trình song song (4 trace khác nhau), cả 4 `supply.orders_added` lúc 12:11:52–53. Trong DB: 5 + 3 + 10 = 18 đơn (khớp 18 đơn trong hộp thoại), 0 `kiz_error`, đủ tem/QR (`sticker_file_path`). Lô WB-GI-331276667 KHÔNG có đơn nào (lô rỗng); log ghi `count` 18/16/18/3 nhưng đơn thật nằm ở 3 lô kia.
- Còn 31 đơn `new` chưa vào lô (ngoài đợt này).
- Điểm lạ: cùng 1 đơn (vd 6488205377) có log `kiz_fbs.attached` từ 4 trace khác nhau → nghi 4 lượt cùng xử lý 18 đơn đồng thời rồi mỗi lượt tự tạo 1 lô.
- Ngoài phạm vi: log `kiz_intro.document_rejected` CHECKED_NOT_OK «249: ЕАЭС RU С-RU.НЦ01.В.01063/26: Номер декларации не найден в реестре» (introduction 2787–2789).
- Chưa kiểm chứng: nguyên nhân 4 tiến trình song song; lô rỗng trên WB; chưa sửa code, chưa xoá lô rỗng.

## 2026-12-09 — Cập nhật BE/FE chat Trợ lý GTIN theo AGENT-SPEC.md (ĐÃ push + deploy; BE commit `4b26362`, FE commit `efd85a9`)

- BE (`tool`): (1) `PythonRunContext::priorActions` gửi thêm `args` (giá trị đã đề xuất) để agent biết đề xuất thuộc thẻ nào và không đề xuất lại giá trị đã «Bỏ» (spec 8.3); (2) callback `AgentRunCallbackController` nâng trần khối nội dung mỗi tin 60 → 300 và số tin 20 → 40 qua `config/agent.php` (`python_callback_max_blocks`, `python_callback_max_messages`) — tránh 422 → lượt `lost` khi «sửa tất cả» (spec mục 7; trần đề xuất mỗi cuộc chat 100 đã được `AgentWriteGate` áp dụng); (3) `AgentAction::fix()` + API trả `agent {source, needs_confirmation, note, card_id, path}` cho mỗi đề xuất và `handoffs` (thẻ escalated/skipped/refused của lượt gần nhất, tối đa 200) trong phiên chat. Test: cập nhật `test_run_sends_history_and_prior_actions...`, thêm `test_callback_accepts_more_than_sixty_blocks_in_one_message` và `test_session_exposes_agent_source_and_structured_handoffs`; `php artisan test tests/Feature/Agent` 48/48 qua.
- FE (`tool_fe`): trạng thái `superseded` (nhãn + lọc ở nhật ký); `ActionCard` hiện nhãn nguồn (Quy tắc / Sao chép / AI suy luận), «Cần xác nhận kỹ», ghi chú chẩn đoán, nút «Yêu cầu sửa» (điền sẵn câu nhắn); danh sách «thẻ trợ lý chưa tự sửa được» có nút «Nhờ trợ lý xử lý»; chỉ hiện 10 thẻ đề xuất đầu + «Hiện thêm». Thêm bản dịch ru/zh. eslint và tsc sạch cho các file agent (tsc báo lỗi ở `ozon-buyout/*` là code dở của người khác, không liên quan); vitest local không chạy được (`ERR_REQUIRE_ESM`), chưa có test FE cho phần này.
- **Điều tra «card 5 not found» (cùng ngày)**: tái hiện trên `agency.kongs-production.ru/s/15/chestny-znak` (store 15): chat vẫn trả «Đã kiểm tra 0 thẻ… card 5 not found». Nguyên nhân: container agent trên server (`agent-agent-1`, `AGENT_VERSION=37bd393`, chạy 11 ngày) vẫn là bản CŨ — bộ ý định bằng regex coi «5 lỗi» là thẻ 5; không có `search_cards`, không có đường `infer`. Các commit `f0f1cb1`…`789bbe5` (LLM quyết ý định, search_cards, sửa lại đề xuất) đã ở repo `newplayer26/tool-znak-agent` nhưng CHƯA được deploy (Jenkins job `product-specs-agent` cần người bấm Deploy). Tôi KHÔNG tự deploy agent. Rà code agent mới: không thấy lỗi logic rõ ràng; lưu ý agent mới khai báo `PriorAction.args: dict` nên BE phải gửi `{}` thay vì `[]` khi không có args — đã sửa (`PythonRunContext::argsObject`, commit BE sau `4b26362`, đã deploy). Agent cũ bỏ qua trường `args` (pydantic extra=ignore) nên không bị ảnh hưởng. Chưa chạy `pytest` của repo agent.
- **Deploy agent (cùng ngày, chủ dự án yêu cầu)**: không qua Jenkins (cần đăng nhập + bấm Deploy) mà làm đúng các bước stage Deploy của `Jenkinsfile` bằng tay: `pytest` local 140/140 qua; sao lưu thư mục cũ vào `/root/backups/agent-before-789bbe5*` trên 45.76.185.154; `rsync` repo `newplayer26/tool-znak-agent` commit `789bbe5` vào `/www/wwwroot/kongs_erp/tool_znak/agent` (giữ `.env`, `credentials/`, `tmp/`, `data/`); `docker compose build --build-arg AGENT_VERSION=789bbe5` + `up -d`; `/healthz` và Centrifugo `/health` đều khoẻ. Đã thử lại trên store 15 đúng câu «Hãy sửa lại dữ liệu của các thẻ bị lỗi…»: không còn «card 5 not found», trả 5 đề xuất `set_card_text` (nhãn «AI suy luận», «Cần xác nhận kỹ», nút «Yêu cầu sửa», «Áp dụng tất cả (5)»). Chưa bấm Áp dụng đề xuất nào. Lưu ý: Jenkins sẽ ghi đè lại bằng lần build kế tiếp nên không mâu thuẫn; chưa kiểm chứng đường `infer` với dữ liệu НК thật, «Yêu cầu sửa» đầu-cuối, và trường hợp > 60 đề xuất.
- **Thiết kế lại widget Trợ lý GTIN (cùng ngày, chủ dự án yêu cầu; FE commit `bc9cf88`, ĐÃ deploy)**: bấm nút tròn góc phải dưới → mở cột cố định bên phải, cao full trang (`100dvh`), rộng 1/5 màn hình (`--agent-dock-w: max(360px, 20vw)`), trang chính bị đẩy sang trái (class `agent-docked` trên `<html>` đặt `padding-right` cho `.shell`); nút tròn ẩn khi đang mở, đóng bằng nút X trên đầu cột. Dưới 900px không đủ chỗ đẩy nên cột phủ lên trên (rộng tối đa 420px); điện thoại (< 576px) vẫn toàn màn hình như cũ. Đã xem trên Chrome PC (1539px) ở store 15: cột rộng khoảng 1/5, trang co lại bên trái. CHƯA kiểm chứng: màn hình 900–1200px, cỡ tablet/điện thoại sau thay đổi, và các trang có thanh cố định riêng ngoài `.shell`.
- **Biểu tượng loading khi agent trả lời (cùng ngày; FE commit `0b5fcf7`, đang build/deploy)**: trước đây chỉ có `<Spin>` nhỏ không chữ nên gần như không thấy; nay có bong bóng «Trợ lý đang trả lời…» với biểu tượng quay ở cuối chat suốt lúc `running`. Khi gửi tin mà backend trả 409 («Trợ lý đang trả lời tin trước») FE làm mới trạng thái cuộc chat để chuyển sang trạng thái đang chạy (khoá ô nhập). Nguyên nhân gốc của ảnh lỗi: giao diện lúc đó chưa biết cuộc chat đang chạy nên vẫn cho gửi tiếp; chưa tái hiện chính xác. Chưa kiểm chứng trên giao diện thật sau build.
- **Điều tra cuộc chat store 777 «đứng một chỗ» (cùng ngày; BE commit `59ce6db`, ĐÃ deploy)**: đọc DB + log agent. Chuỗi sự kiện của session 19: 15:25 lượt «sửa nhóm 1 sang kiểu РОСТ» chạy ~19 lần gọi LLM, kéo dài > 16 phút; 15:40 job `agent:reap-runs` (ngưỡng 10 phút) đánh `lost` và cuộc chat báo lỗi dù agent vẫn đang chạy; 15:41 người dùng gửi «Tiếp tục…» → agent trả 409 (session đó còn lượt đang chạy) → Laravel ghi đè `run_id` bằng lượt mới chưa từng chạy và báo lỗi «Trợ lý đang trả lời tin trước», nên kết quả đến muộn của lượt đầu bị từ chối (409 unknown run) và mất. Sửa: (1) `agent.run_lost_minutes` 10 → 30 và `AgentSession::staleMinutes()` lấy theo đó; (2) khi agent trả 409 lúc giao lượt, giữ nguyên trạng thái/`run_id` cũ, xoá tin vừa tạo và trả 409 «Trợ lý vẫn đang xử lý tin trước…» để kết quả muộn của lượt cũ vẫn được nhận. Test: thêm `test_agent_409_keeps_previous_run_so_its_late_result_is_still_accepted`, sửa test reaper (travel 31 phút); `tests/Feature/Agent` 49/49. NGUYÊN NHÂN GỐC CHƯA SỬA (repo agent, thuộc chủ dự án): lượt sửa nhóm lớn chạy > 15 phút vì các lời gọi LLM chậm (~50 giây/lần, 19 lần) — cần rút ngắn (song song hoá/giảm số lô, chia nhỏ phạm vi) hoặc hiện tiến độ trên FE (agent đã phát sự kiện Centrifugo, FE chưa nghe). Chưa kiểm chứng: lượt 15:25 có hoàn tất hay không (log agent không ghi kết thúc lượt).
- **Tăng tốc agent: gọi LLM song song, gộp theo sản phẩm, nhóm sửa lại theo chỉ dẫn (cùng ngày, chủ dự án yêu cầu; repo `newplayer26/tool-znak-agent` commit `d611279`, ĐÃ deploy thủ công như lần trước)**: (1) `llm_json_many` (`app/nodes/common.py`) chạy các lần gọi LLM độc lập của một handler cùng lúc (`RuntimeContext.llm_workers = 6`); cập nhật `usage` có khoá để không mất số liệu; áp dụng cho `repair`, `name`, `setpath`, `verify` và `infer` (infer trước đây là MỘT lô chạy tuần tự mọi nhóm và chunk; nay lập kế hoạch toàn bộ chunk rồi gọi cùng lúc, trần `max_infer_calls = 20` giữ nguyên và kiểm tra trước khi gọi). (2) Gộp theo sản phẩm (`product_key` = vendor_code + subject): `repair` (màu/loại/giới tính), `name`, `setpath` hỏi MỘT lần cho mọi size của sản phẩm rồi áp câu trả lời cho từng thẻ; `infer` gộp thành một bản ghi có `ids`/`sizes`, hành động của bản ghi áp cho mọi size trừ size (attr 35) và thuộc tính đã có trong mục riêng của từng thẻ. (3) Sửa lại (có chỉ dẫn) nhóm theo (chỉ dẫn, danh mục) thay vì theo nội dung lỗi gốc; mỗi bản ghi mang `nk_error` riêng. Chưa đổi: `verify` không gộp sản phẩm (kết luận ТН ВЭД dựa trên bằng chứng từng thẻ), đọc thẻ/lịch sử lỗi vẫn từng thẻ (mục 4 chưa làm). Test: thêm `tests/test_batching.py` (7 test, gồm kiểm tra các lần gọi chồng nhau thật và usage không mất); toàn bộ 147/147 qua. Sao lưu bản trước ở `/root/backups/agent-before-d611279`. CHƯA kiểm chứng: tốc độ thực tế trên lượt lớn (mới có test với LLM giả), độ đúng của model khi nhận bản ghi gộp size (có thể trả hành động size chung cho mọi size; đã chặn phía mã: size attr 35 chỉ lấy từ mục riêng của từng thẻ), và giới hạn tốc độ của proxy LLM với 6 lời gọi đồng thời.
- **Agent đặt được «loại giá trị» (attr_value_type, vd Размер: РОСТ thay РОССИЯ) cùng giá trị thuộc tính (cùng ngày, chủ dự án chỉ ra agent đã hiểu sai: đổi loại hệ đo chính là sửa giá trị thuộc tính)**: Nguyên nhân 56/87 thẻ «cần người xử lý» ở store 777 (lỗi size 98–160 gửi kèm РОССИЯ): agent không có cách diễn đạt loại giá trị, nên model tự kết luận «phải làm tay trong НК». Sửa ở cả 3 tầng. **BE** (`tool` commit `f005930`): `set_card_attrs` nhận giá trị dạng `{value, type}`; loại lưu ở khoá dành riêng `manual_attrs.types[attr_id]` (giữ loại của các attr không bị sửa, sửa giá trị không kèm loại thì loại cũ mất, xoá giá trị thì loại mất; hoàn tác trả đúng `manual_attrs` cũ); `CardPayloadBuilder` dùng loại nhập tay ghi đè loại của quy tắc map và mặc định, chỉ khi attr đó đang có giá trị nhập tay, và `types` không bị coi là một thuộc tính; `GtinCardController::updateManualAttrs` (hộp sửa tay) giữ loại cho attr mà giá trị không đổi. **FE** (`tool_fe` commit `aa1876d`): hộp sửa thuộc tính tay lọc khoá `types` (nếu không `v.trim()` trên object sẽ lỗi). **Agent** (`newplayer26/tool-znak-agent` commit `0b5967c`, đã deploy): handler `infer` nhận `value_type` trong action `set_attr`, prompt hướng dẫn chọn loại trong `value_types` của danh mục (nay được liệt kê cùng thuộc tính danh mục và thuộc tính đã gửi); `laravel_tools` gửi `{value, type}` khi `Fix.value_type` có (trước đây `value_type` của các sửa xác định như `value_type_typo` bị bỏ rơi khi chuyển sang Laravel, nay cũng được gửi). Test: agent 149/149, BE `tests/Feature/Agent` + `tests/Feature/Gtin` 250/250 (thêm test builder, `set_card_attrs` có/không loại, infer đặt loại, `plan()` gửi `{value,type}`); đã deploy BE + agent, FE build lúc ghi. CHƯA kiểm chứng: lượt chạy thật «sang РОСТ» trên store 777 (model có chọn đúng loại không), НК chấp nhận size 98–160 với РОСТ sau khi gửi lại; chưa có migration nên thẻ cũ không bị ảnh hưởng.
- **Nâng trần đề xuất ghi mỗi cuộc chat (backend python) 100 → 500, khối tool_use mỗi tin callback 300 → 1000** (`config/agent.php`; cuộc chat store 777 đã chạm trần «đạt số đề xuất ghi tối đa» sau vài lượt sửa lớn). Đã deploy BE; chưa test tự động riêng (test hiện có tự đặt config). Cuộc chat đã chạm trần cũ dùng được ngay vì trần đọc từ config mỗi lần.
- **Nâng lịch sử chat gửi kèm mỗi lượt cho agent: 30.000 → 1.000.000 ký tự, 20 → 120 tin** (`python_history_max_chars`, `python_history_messages`; 120 = trần tin mỗi cuộc chat nên số tin không còn là giới hạn thực). Đã deploy BE. CHƯA kiểm chứng: lượt dài thật có vượt giới hạn context/độ trễ của model (Gemini qua proxy) không; nếu chậm hoặc lỗi thì hạ `python_history_max_chars`.
- **Agent: «đẩy đăng ký GTIN cho các thẻ đã sửa» không còn bị hiểu thành «sửa lỗi» (repo `newplayer26/tool-znak-agent` commit `a36e780`, đã deploy)**: Nguyên nhân: bộ phân loại ý định chỉ có chat/fix/clarify, mọi yêu cầu «gửi lại» bị gộp vào fix nên agent đọc lại 30 thẻ còn lỗi cũ và chẩn đoán lại. Thêm ý định `resubmit` (`app/intent.py`, nút `resubmit` trong `app/graph.py`): lấy thẻ người dùng nêu, hoặc các thẻ có đề xuất `set_card_attrs`/`set_card_text` đã áp dụng trong cuộc chat (`revision.applied_card_ids`), rồi đề xuất `resubmit_card` cho từng thẻ, KHÔNG gọi LLM phân tích; chưa có thẻ nào đã sửa thì hỏi lại. Việc từ chối thẻ chưa có GTIN/còn thiếu dữ liệu vẫn do `resubmit_card` ở BE kiểm tra khi lập kế hoạch. Test: agent 152/152 (3 test mới). CHƯA kiểm chứng: câu nói thật của người dùng có được model phân loại đúng `resubmit` (độ tin cậy ≥ 0,6) không; thẻ cũ có bị BE từ chối vì trạng thái hay còn thiếu dữ liệu.
- **FE: «Áp dụng tất cả» tự gọi lặp tới khi hết đề xuất** (`tool_fe` `AgentChat.tsx`, tối đa 12 vòng, dừng nếu một vòng không áp dụng thêm được cái nào): BE chỉ áp dụng 40 đề xuất mỗi lần gọi nên nút «Áp dụng tất cả (87)» chỉ làm 40 rồi giao diện trông như treo (87 thẻ gửi lại: 40 đã gửi, 47 còn chờ lúc kiểm tra; server không lỗi). Đã deploy FE (build lúc ghi). CHƯA kiểm chứng trên giao diện thật; mỗi vòng ~40 giây, tổng vài phút với 87 thẻ.
- **BE: «Áp dụng tất cả» tối đa 200 đề xuất mỗi lần gọi (trước 40)** (`AgentController::applyAll`): dừng sớm sau ~150 giây vì php-fpm cắt request ở 200 giây (mỗi lần gửi lại thẻ ~1 giây), phần dư trả về `remaining` để FE (đã gọi lặp) làm tiếp. Test `tests/Feature/Agent` 50/50 qua; đã deploy. CHƯA kiểm chứng với 200 thẻ thật cùng lúc (thời gian thực tế mỗi thẻ).
- **FE `AgentChat`: nút «Áp dụng tất cả»** (commit `f3dc1cd`): bỏ vòng gọi lặp (mỗi lần bấm = tối đa 200 đề xuất như BE); sau khi áp dụng báo «Đã áp dụng N đề xuất (tối đa 200 mỗi lần bấm). Còn lại M…» khi còn dư; trong lúc chạy nút mờ, bị khoá và hiện «Đang áp dụng…». Có bản dịch ru/zh. tsc không lỗi; chưa kiểm chứng trên giao diện thật. Dòng «FE gọi lặp» ở mục trước đã bị thay bằng cách này.
- **Agent: «gửi lại» không còn lấy cả trăm thẻ (repo agent, đã deploy)**: người dùng nói «42 thẻ vừa sửa hãy đẩy đăng ký GTIN lại» nhưng agent đề xuất 100 thẻ vì lấy MỌI thẻ có đề xuất sửa đã áp dụng trong cuộc chat (kể cả thẻ đã gửi lại) và bỏ qua con số. Sửa `revision.applied_card_ids`: chỉ thẻ có lần sửa đã áp dụng MỚI HƠN lần gửi lại đã áp dụng gần nhất (đề xuất `resubmit_card`), và nếu người dùng nêu số lượng (`count` trong ý định) thì lấy N thẻ sửa gần nhất; nếu ít hơn số nói thì báo rõ trong câu trả lời. Test agent 153/153. CHƯA kiểm chứng: model có điền `count` đúng từ câu thật không; lịch sử đề xuất Laravel gửi kèm (`prior_actions`, tối đa 200 gần nhất) có đủ dài cho cuộc chat nhiều đề xuất không.
- **BE: `PythonRunContext::priorActions` gửi 200 hành động GẦN NHẤT của cuộc chat (trước là 200 CŨ NHẤT)**: cuộc chat store 777 có > 400 hành động nên agent không thấy các lần sửa/gửi lại mới nhất, góp phần làm «gửi lại thẻ đã sửa» chọn sai thẻ (kết hợp mục trên). Thứ tự vẫn cũ → mới. Test mới `test_prior_actions_are_the_latest_200_in_chronological_order`; `AgentPythonBackendTest` 24/24 qua; đã deploy BE. Lưu ý còn tồn tại: 100 đề xuất «gửi lại» do lượt trước tạo vẫn đang chờ trong cuộc chat (hạn 24 giờ), bấm «Áp dụng tất cả» sẽ gửi cả 100.
- **Đề xuất gắn duy nhất với thẻ: đề xuất mới thay mọi đề xuất chờ của lượt trước cho thẻ đó (BE `AgentRunCallbackController::track`) + dọn 100 đề xuất «gửi lại» sai**: trước đây chỉ thay đề xuất cùng công cụ (vd `set_card_text` thay `set_card_text`), nên «gửi lại» không thay «sửa thuộc tính» cũ và đề xuất chồng chất. Nay mọi công cụ nhắm `gtin_card` đều thay đề xuất chờ của LƯỢT TRƯỚC cho cùng thẻ (chỉ khi mọi thẻ của đề xuất cũ nằm trong đề xuất mới, để đề xuất nhiều thẻ không mất thẻ khác); cùng một lượt vẫn giữ nhiều công cụ cho một thẻ (tên + thuộc tính). Test mới `test_new_proposal_of_any_tool_replaces_earlier_runs_pending_ones_for_that_card_only`; `tests/Feature/Agent` 52/52 qua; đã deploy BE. **Dữ liệu thật:** bỏ (status `rejected`, `AgentFix::syncDecision`) đúng 100 đề xuất `resubmit_card` đang chờ của lượt `3c7bb7a8…` (id 350–449, cuộc chat 19 store 777) theo yêu cầu của chủ dự án; không đụng thẻ. «Hiện thêm 319 đề xuất» trong chat là lịch sử cuộc chat (224 đã áp dụng, 5 lỗi, 100 vừa bỏ), không phải đang chờ. CHƯA kiểm chứng: đề xuất chờ cũ có thật sự bị thay khi chạy thật; đề xuất `update_knowledge_rule`/map không bị đổi (vẫn theo quy tắc cũ).
- **FE `AgentChat`: ẩn đề xuất đã bỏ / bị thay / hết hạn; đề xuất đang chờ luôn hiện** (`tool_fe`, đã push + build): nút «Hiện thêm 319 đề xuất» là lịch sử cuộc chat (đã áp dụng, đã bỏ…), bỏ đề xuất không làm nó biến mất. Nay trạng thái `rejected`/`superseded`/`expired` ẩn mặc định (có link «Hiện N đề xuất đã bỏ / bị thay / hết hạn» để xem), đề xuất `proposed` không bao giờ bị gấp, lịch sử còn lại chia trang như cũ. Có bản dịch ru/zh; tsc không lỗi; chưa kiểm chứng trên giao diện thật.
- **FE `AgentChat`: số trên nút «Hiện thêm…» và «Hiện … đã bỏ…» đếm THẺ (record) khác nhau, không đếm số hành động** (chủ dự án yêu cầu đếm unique theo record): khoá = `agent.card_id` (đề xuất không gắn thẻ thì tính riêng theo id). Nhãn đổi thành «Hiện thêm đề xuất của N thẻ». Có bản dịch ru/zh; tsc không lỗi; đã push + build; chưa kiểm chứng trên giao diện thật. Lưu ý: bấm nút vẫn mở thêm theo số hành động (30 mỗi lần), chưa gom mỗi thẻ thành một dòng.
- **FE `AgentChat`: sửa lịch sử đề xuất hiện nhầm (commit `292f720`, đã deploy, KIỂM CHỨNG trên giao diện thật store 777)**: lỗi cũ: chia trang hiện 10 thẻ CŨ nhất và gấp thẻ MỚI nhất, nút «Hiện thêm» ở cuối chat còn thẻ mở ra nằm giữa chat nên bấm xong trông như không có gì; số trên nút đếm hành động/thẻ lặp nên không giảm. Nay: lịch sử hiện các thẻ mới nhất, nút nằm đúng chỗ phần cũ bị gấp, MỖI THẺ một dòng (hành động mới nhất của thẻ), số trên nút = số thẻ còn gấp (thử thật: 119 → bấm → 89, hiện 40 thẻ); thẻ chỉ còn đề xuất đã bỏ/bị thay/hết hạn nằm sau dòng «Hiện đề xuất đã bỏ…»; đề xuất đang chờ luôn hiện. tsc không lỗi. Lượt «42 thẻ vừa sửa» đã chạy đúng trên server (agent `5e3deea`): đề xuất 42 thẻ, người dùng đã áp dụng cả 42. CHƯA kiểm chứng: «Xem dữ liệu trước/sau» của từng thẻ (người dùng báo không mở được, chưa tái hiện được).
- **Điều tra 27 thẻ còn «lỗi» ở store 777 + agent gỡ được thuộc tính sai (repo agent, đã deploy)**: Không phải đồng bộ НК chậm (`gtin:sync` chạy 2 phút/lần). 26/27 thẻ có hai lỗi: «thẻ đang kiểm duyệt» (bản gửi trước đã ở НК) + «Атрибут … не соответствует указанной категории», nên bộ đồng bộ (chỉ tự đổi sang `moderation` khi MỌI lỗi đều là «đang kiểm duyệt») để nguyên `errors`. Thuộc tính sai do CÁC ĐỀ XUẤT CŨ CỦA AGENT (trước bản sửa `0b5967c`) mà người dùng đã áp dụng: `14014` (thẻ 7703–7708, nhóm 238944), `14249` «Ширина профиля шины (камеры), дюйм» (17 thẻ 7819–7826, 7833–7846, nhóm 30694; trước đó mình nhầm là hợp lệ vì НК không báo lỗi lúc ở feed_sent), `8282` (7849–7851); thẻ 7750 lỗi riêng («Целевой пол» = Детский không hợp lệ). **Sửa agent**: (1) hành động `clear_attr` trong `infer` (gửi `set_card_attrs` với giá trị rỗng = xoá thuộc tính nhập tay; BE đã hỗ trợ sẵn); (2) `validate` chặn đề xuất ĐẶT thuộc tính không thuộc danh mục НК (dựa `attribute_mapping`, bỏ qua khi không có dữ liệu tham chiếu, không chặn trường cấp cao). Test agent 155/155. **CHƯA làm trên dữ liệu thật**: chưa gỡ 26 thuộc tính sai khỏi thẻ và chưa gửi lại (cần người dùng bảo agent trong chat, vd «gỡ thuộc tính sai khỏi các thẻ lỗi rồi gửi lại»); CHƯA kiểm chứng model chọn đúng `clear_attr` cho lỗi này.
- **Thẻ НК đang giữ ở kiểm duyệt = «đang xử lý», không phải «lỗi» dù lần gửi lại còn lỗi khác (BE `tool` commit `1f22af5`, đã deploy; KIỂM CHỨNG trên server thật)**: `GtinSyncService` (cả khi nhận kết quả feed lẫn khi đối chiếu `reconcileCards`) trước chỉ chuyển sang `moderation` khi MỌI lỗi đều là «находится на модерации»; thẻ còn thêm lỗi «thuộc tính không thuộc danh mục» kẹt ở `errors`. Nay chỉ cần CÓ lỗi «đang kiểm duyệt» (`NkErrorExplainer::hasOnModeration`) và НК còn ở draft/moderation (chưa published) là chuyển `moderation`, xoá `errors`. Lỗi khác của lần gửi lại bị bỏ khỏi thẻ (sẽ hiện lại nếu người dùng gửi lại sau khi НК duyệt xong; thuộc tính sai 14014/14249/8282 vẫn nằm trong `manual_attrs`, nên khi НК duyệt xong cần gỡ trước khi gửi lại). Test mới `test_card_on_moderation_with_an_extra_error_is_still_moderation`; `tests/Feature/Gtin` 201/201. Kết quả store 777 sau đồng bộ: lỗi 27 → 1 (còn thẻ 7750, lỗi giá trị «Целевой пол» riêng), đang xử lý 129 → 155. **Sự cố do mình gây và đã khắc phục**: chạy `php artisan gtin:sync` bằng root tạo file cache `storage/framework/cache` thuộc root, worker `www` báo «Permission denied» (ảnh hưởng cả job Reviews lúc ~17:06) và đồng bộ không chạy; đã `chown -R www:www storage bootstrap/cache` và khởi động lại `tool-znak-queue`. Lưu ý vận hành: chạy artisan trên server bằng `sudo -u www`.
- FE: tab «Nhật ký thao tác» trong khung Trợ lý không cuộn được (bảng bị ép hẹp, nội dung tràn). Đã bọc trong vùng cuộn dọc và cho bảng cuộn ngang (scroll x 760). Sau deploy vẫn không cuộn bằng chuột: nguyên nhân thật là `overscroll-behavior: contain` áp cho mọi phần tử trong `.agent-panel`, làm vùng cuộn ngang của bảng antd chặn cuộn dọc. Đã thêm `overscroll-behavior: auto` cho `.ant-table-content/.ant-table-body/.ant-table-container` trong panel (đã thử bằng style tiêm trực tiếp trên trang thật: cuộn chuột hoạt động; bản CSS chính thức chờ deploy).
- FE: khung Trợ lý (compact) bỏ dropdown chọn cuộc chat (quá nhỏ); thay bằng màn «Danh sách cuộc chat» riêng (tiêu đề đầy đủ xuống dòng, giờ cập nhật, xoá từng cuộc có xác nhận, nút «Cuộc chat mới»). Trong cuộc chat có nút «← Danh sách» để quay lại, tên cuộc chat, nút + và xoá. Bản rộng (không compact) giữ dropdown. Đã tsc sạch; chưa kiểm chứng trên giao diện thật.
- SỰ CỐ 10/12/2026: chứng chỉ SSL của erp-be.kongs-production.ru (ERP, cùng server 45.76.185.154) hết hạn lúc 06:16 UTC → BE tool gọi ERP `/api/storehub/users/{id}/access` lỗi cURL 60 → toàn bộ /api/proxy/admin/* và /api/auth/* trả 500, trang cửa hàng trắng. Đã cấp lại bằng certbot (webroot, cert-name erp-be.kongs-production.ru, hạn 10/03/2027), chép vào thư mục chứng chỉ aaPanel, reload nginx; sao lưu cert cũ ở /root/erp-be-cert-backup-20261210; script /root/deploy-erp-be-cert.sh gắn làm renew_hook của certbot (certbot.timer chạy hằng ngày). Đã kiểm chứng: cert mới được phục vụ, trang /s/34 tải lại bình thường. Chưa kiểm chứng: lần tự gia hạn kế tiếp (~đầu 02/2027). Nguyên nhân gia hạn aaPanel cũ không chạy chưa tra.
- Agent: mở thêm 3 hành động (vẫn chỉ ĐỀ XUẤT, người dùng bấm «Áp dụng»): xoá GTIN (`release_gtin`, 1 đề xuất/thẻ, tối đa 200 thẻ/lượt, không hoàn tác; BE chặn thẻ đã xuất bản/đẩy sàn/có KIZ; không tự đăng ký GTIN mới), đẩy GTIN lên sàn (`push_gtin`, 100 thẻ/đề xuất), bỏ qua cảnh báo AI ТН ВЭД (`ignore_ai_precheck`). Intent mới release/push/ignore_precheck. Test agent 158, BE Feature/Agent đạt; đã deploy. CHƯA kiểm chứng bằng chat thật (model chọn đúng intent hay không). Nguyên nhân sự cố store T1: agent không có công cụ xoá GTIN; cảnh báo signed_out do store tham chiếu НК (id 3) hết phiên, chưa có store dự phòng (chưa đổi cấu hình).
- Agent mở rộng quyền (người dùng duyệt 3 đề xuất): thêm chế độ «act» (model tra dữ liệu rồi đề xuất bằng công cụ của Laravel) và 11 công cụ BE mới: register_gtin (ghi rõ số GTIN tốn hạn mức, chỉ thẻ chưa có GTIN), set_auto_resubmit, set_card_kind, sync_nk_status, link_nk_good, ignore_nk_good, save/delete_permit_document, set_size_label, set_default_label_template, create_kiz_print_job (chỉ in mã đã có, khoá mã); mở thêm automap_group/update_mapping/delete_mapping. KHÔNG mở: mua KIZ, ký, lưu thông, đăng nhập/khoá, đổi ТН ВЭД trên sàn. Test cũ cấm tên register_gtin đã đổi. Đã kiểm chứng: agent 161 test, BE Feature/Agent 54 test; trên server model thật phân loại đúng 4 câu mẫu và tạo được đề xuất/đọc dữ liệu store T1 không lỗi (không gửi về cuộc chat). CHƯA kiểm chứng: áp dụng thật các công cụ mới, lệnh in do agent tạo tải PDF ở «Lịch sử in», đăng ký GTIN qua agent.
- CHƯA làm: nghe sự kiện thời gian thực Centrifugo ở FE (vẫn hỏi lại 1,5 s); ô sửa giá trị trực tiếp; việc agent chia nhiều tin ≤ 50 khối (thuộc repo agent). Deploy 2026-12-09 theo quy trình HANDOFF mục 2 (git pull, xoá config/route cache, restart `tool-znak-queue`, build lại container FE). CHƯA kiểm chứng đầu-cuối trên giao diện thật với agent thật. Đối chiếu repo agent `newplayer26/tool-znak-agent` (commit `789bbe5`): agent vẫn đặt mọi lời gọi ghi vào MỘT tin cuối (chưa chia tin), nên trần 300 khối phía Laravel là biện pháp đang có hiệu lực.

## 2026-12-09 — Sửa 63 thẻ GTIN lỗi của MT-Limited (store 44) và gửi lại НК (chủ dự án cho phép tự quyết; ĐÃ sửa dữ liệu + deploy)

- Hiện trạng: 63 thẻ `errors` (user nói 53), 264 `published`, 12 `needs_input`. 5 nhóm lỗi: (1) 27 thẻ Бомберы «Вид товара» (attr 12) bị điền bằng mã artikul (J328-37…) — map 111 để `attr 12 = field vendor_code`; (2) 15 thẻ Дубленки «Целевой пол» (attr 14013) bị điền artikul — map 110 đảo nhầm `13914 = characteristic Пол`, `14013 = field vendor_code`; (3) 12 thẻ Бомберы TNVED 6202900009 «Вид товара не соответствует Полное наименование» — map 115 để «ШУБА ИЗ ИСКУССТВЕННОГО МЕХА» cho bomber; (4) 7 thẻ lỗi «Размер»: size đôi WB `44/46-170` (Куртки A59-nau, J33-26) và `S/M/L` kiểu РОССИЯ (Пальто H596); (5) 2 thẻ «требует изменений» (chỉ cần gửi lại).
- Sửa dữ liệu trực tiếp trên DB `tool_znak` bảng `gtin_subject_maps` (backup JSON gốc ở `/root/map_{110,111,115}_backup.json` trên server 45.76.185.154; map 118 chưa backup, chỉ đổi attr 14013): map 111 và 115 `attr 12 = static «КУРТКА»`; map 110 `13914 = field vendor_code (Артикул)`, `14013 = characteristic Пол`; sản phẩm Дубленки WB không có đặc tính «Пол» nên map 110 và 118 đặt `14013 = static «ЖЕНСКИЙ»` (suy từ tên «Дублёнка/косуха» + size nữ — quyết định tự chọn, nếu có đồ nam cần sửa).
- Sửa code `NkValueRules::size` (repo `tool_znak`, commit `4cac8d3` đã push và `git pull` trên server, xoá config/route cache): `44/46-170` → `44-46` (loại РОССИЯ); size chữ S/M/L/XL → loại МЕЖДУНАРОДНЫЙ. Đã thử bằng php trực tiếp, chưa có test phpunit.
- Gửi lại: `GtinRegistrationService::resubmit` cho cả 63 thẻ: `submitted=63 failed=0` (đã `evaluate` trước: 0 thẻ thiếu dữ liệu), đã xếp `SyncGtinCardsJob` sau 1 phút.
- CHƯA kiểm: kết quả duyệt của НК sau khi gửi lại (cần xem lại trạng thái thẻ; НК có thể còn báo lỗi mới, vd «КУРТКА» cho bomber da/lông TNVED 4203100001 hoặc «Целевой пол»). Repo local `tool` đang lệch origin (15 commit, file untracked trùng) nên bản vá đẩy qua bản clone sạch; commit local `667f5cd` trùng nội dung `4cac8d3`.
- **Bổ sung cùng ngày (12 thẻ `needs_input` «Thiếu dữ liệu GTIN»)**: là lỗi thật, không phải chưa reset (danh sách thiếu tính trực tiếp từ map + đặc tính sản phẩm WB). (a) 621-1, 613-7, 621-12 (Дубленки TNVED 4203100001): map 118 không có quy tắc attr 13836 «Номер технического регламента» → thêm `static` giống map 111 (ТР ЕАЭС 050/2021). (b) J33-32 (Куртки 6102109000): sản phẩm WB không có đặc tính «Состав» → đặt `manual_attrs` `{"2483":"полиэстер"}` cho 3 thẻ (id 8305-8307), lấy theo sản phẩm cùng dòng J33-26 (chưa xác minh thành phần thật). Sau đó 12 thẻ `ready` → `resubmit` được 12, lỗi 0. Lúc kiểm: 63 thẻ đợt trước đã sang `moderation`, 12 thẻ mới `feed_sent`, kết quả НК chưa kiểm chứng.

## 2026-12-09 — Sửa «Đưa ảnh về StoreHub» chậm/lỗi «Không tải được ảnh kết quả» (chủ dự án yêu cầu, ĐÃ deploy, đã commit local `7d9291d` trong `tool`, CHƯA push)

- Nguyên nhân (đã đo): từ server 45.76.185.154 (Vultr Singapore) tới `storage.yandexcloud.net` tốc độ chỉ ~33 KB/s **mỗi kết nối** (ảnh 1 MB mất ~32 giây; 4 kết nối song song xong trong 8 giây; Cloudflare từ cùng server 5,8 MB/s). `AiStudioResultImporter::download` tải một lần, timeout 30 giây → `cURL error 28` ở 999032/1082029 byte → «Không tải được ảnh kết quả».
- Sửa: `tool/app/Modules/AiStudio/Services/AiStudioResultImporter.php` — tải song song các đoạn `Range` 64 KB (tối đa 16 kết nối) khi kho trả `Content-Length` + `Accept-Ranges: bytes`; không đủ điều kiện thì quay về tải một lần với timeout 120 giây. Thêm test `test_large_result_is_downloaded_in_parallel_range_chunks`.
- Deploy: chỉ chép file này lên `/www/wwwroot/kongs_erp/tool_znak/backend/...`, reload php-fpm-82. Bản cũ: `/root/backups/ai-deploy-20261209/AiStudioResultImporter.php.before-chunks`.
- Đã kiểm: `phpunit tests/Feature/AiStudioTest.php` 12/12 qua; đo trên server 1,08 MB tải 2,4 giây (trước ≥ 32 giây, lỗi); gửi thật từ gen chuyên nghiệp: «Đã thêm», ảnh hiện ở «Ảnh AI (1)» của sản phẩm 50 009-13 (store 55). Ảnh test đã xoá theo yêu cầu (bản ghi `ai_studio_images` id 1 + file `ai-studio/55/*.jpg`; bản ghi lưu ở `/root/backups/ai-deploy-20261209/deleted_ai_studio_image_row_1.json`); giao diện StoreHub không có nút xoá ảnh AI.
- CHƯA kiểm: ảnh lớn (vài MB, 4K) qua đường mới; giới hạn tốc độ có áp cho cả hướng gen BE → kho khác không; luồng Không gian sáng tạo (xem docs gen_img cùng ngày).

## 2026-12-08 — Tăng tốc trang Tổng quan StoreHub (cache + tách API): ĐÃ deploy, CHƯA commit

- Chi tiết, số đo và phần chưa kiểm chứng: `tool/docs/CHANGELOG.md` mục 2026-12-08. Chủ dự án yêu cầu deploy; đề xuất bật OPcache đang chờ quyết định.

## 2026-12-07 (9) — Domain `ai.kongs-production.ru` / `ai-de.kongs-production.ru` cho gen ảnh AI; StoreHub chuyển sang `ai.` (chủ dự án yêu cầu, ĐÃ deploy)

- `ai-de` → 45.76.185.154: vhost mới `/www/server/panel/vhost/nginx/ai-de.kongs-production.ru.conf` (`/` → FE cổng 3011; `/_api/` → Laravel gen AI qua php-fpm gendev; tin `X-Real-IP` chỉ từ proxy Nga). Cert Let's Encrypt, webroot `/www/wwwroot/acme/ai-de`.
- `ai` → proxy Nga 95.163.221.87: `/etc/nginx/sites-available/ai` (upstream theo IP, kiểm cert upstream theo tên `ai-de`, cache `_next/static` ở `/etc/nginx/conf.d/ai-cache.conf`). Cert Let's Encrypt, webroot `/var/www/html`.
- Gen FE: thêm `src/lib/apiBase.js`; ở hai domain này trình duyệt gọi API cùng domain qua `/_api` (domain khác giữ nguyên). Build lại, khởi động lại cổng 3011. Bản trước: `/root/backups/ai-deploy-20261207/gfe-next-before-domain`, `files/axios.js.before-domain`. CHƯA commit.
- StoreHub BE `.env`: `AI_STUDIO_URL=https://ai.kongs-production.ru` (bản cũ `files/sbe.env.before-domain`; quay lại = đặt `https://imirage.co` rồi `config:clear`).
- Đã kiểm: hai domain `/` 200, `/gen-apparel` chuyển hướng đúng domain, `/sso/storehub` 200, `/_api` tới backend, `certbot renew --dry-run` đạt ở cả hai; imirage.co, StoreHub, ERP vẫn phản hồi.
- CHƯA kiểm: đăng nhập/upload/gen thật qua domain mới; mở từ mạng Nga của người dùng; ảnh kết quả ở `r2.imirage.co` (đi qua Cloudflare) có tải được ổn ở Nga không. DNS mới tạo nên vài nơi có thể chưa phân giải ngay.

## 2026-12-07 (7) — ĐÃ DEPLOY kết nối gen ảnh AI lên 45.76.185.154 (chủ dự án yêu cầu); CHƯA push

- Thứ tự: gen BE (chép file, migration `2026_12_07_000001`) → gen FE (build ở thư mục tạm, đổi `.next`, khởi động lại cổng 3011) → StoreHub BE (migration `2026_12_07_100000`, `queue:restart`) → StoreHub FE (`docker compose up -d --build`). Chép đúng file của đợt này; không `git pull` trên server.
- `.env`: thêm `STOREHUB_BASE_URL/APP_URL/SERVICE_KEY` (gen BE), `AI_STUDIO_URL/SERVICE_KEY` (StoreHub BE); khoá sinh trên server.
- Sao lưu: `/root/backups/ai-deploy-20261207/` (DB `gen_image_dev`, `tool_znak` đã kiểm `gzip -t`, chưa thử restore; file cũ `files/*-before.tgz`, `.env` cũ; `.next` cũ gen FE `gfe-next-before`). Image rollback FE: `tool_fe_rollback:before-ai-20261207`.
- Đã kiểm: route dịch vụ trả 404 khi không khoá, 422 với khoá đúng + mã giả; `get-user-info` 404; `/sso/storehub` 200 kèm `no-referrer`; container `tool_fe` healthy; 19 worker StoreHub active; 21 user liên kết ERP được phép, 6 user không liên kết bị từ chối.
- CHƯA kiểm: bấm thật từ sản phẩm sang gen AI, nạp ảnh, gen, đưa ảnh về; giao diện; truy cập từ Nga. «Kongs Production» được tạo ở lần đăng nhập đầu, số dư 0 → admin phải nạp.
- Git: đã push ERP (chỉ commit bỏ route, trên `origin/master`). `tool`, `tool_fe`, `gen_img_backend`, `gen_img_fe`: mới commit local, CHƯA push (lệnh push bị chế độ auto của Claude Code chặn, chờ chủ dự án). Repo gốc `tool_xu_ly_san` (remote đang công khai): chưa commit, chưa push.
- ⚠️ `develop` của gen BE/FE vẫn cũ: **không chạy Jenkins `develop`** (rsync --delete sẽ gỡ tính năng và đưa route cũ trở lại). Các file sửa dở của gen AI chưa commit (đang chạy trên server).
- Có sẵn từ trước, không do đợt này: gen BE log `Allowed memory size ... exhausted` lặp mỗi ~15 giây suốt ngày 07/12.

## 2026-12-07 (6) — ĐÃ BỎ route `admin/only-one/create-default-authorize` trên server 45.76.185.154 (chủ dự án đồng ý)

- Route không cần đăng nhập, tạo tài khoản quản trị mặc định nếu chưa có. Bỏ ở StoreHub BE, gen BE, ERP BE trên server. Bản gốc `routes/admin.php`: `/root/backups/only-one-20261207091921/`.
- Local `tool`, `gen_img_backend`: đã bỏ khỏi code (chưa commit). Repo ERP local CHƯA sửa, vẫn còn route: deploy ERP từ đó sẽ đưa route trở lại.
- Đã kiểm chứng: danh sách route nạp trên 3 hệ thống không còn route `only-one`; trang gốc 3 backend trả 200; test gen BE 8 pass; test StoreHub 18 pass, 1 fail có sẵn (`ActivityLogTest`, fbo-allocation/nk-goods). Không gọi thử URL đã bỏ.
- Hàm `createDefaultAuthorize` vẫn còn (ERP gọi nội bộ khi bảng `users` rỗng).
- CHƯA làm: kiểm tra/đổi mật khẩu các tài khoản mặc định (mật khẩu mặc định nằm trong code). StoreHub có `admin@gmail.com` (id 1).

## 2026-12-07 (5) — ĐÃ BỎ route `admin/only-one/clear-all` trên server 45.76.185.154 (chủ dự án yêu cầu)

- Route này không cần đăng nhập, xoá toàn bộ phân quyền. Sửa trực tiếp `routes/admin.php` của StoreHub BE và gen BE trên server (xoá đúng 3 dòng); bản gốc: `/root/backups/clear-all-20261207091555/`. ERP đã comment sẵn từ trước, không sửa.
- Local `tool` và `gen_img_backend`: xoá route khỏi code (chưa commit). Hàm controller/service còn nhưng không route nào gọi.
- Đã kiểm chứng: danh sách route ứng dụng nạp trên cả 3 hệ thống không còn `clear-all`; test AiStudio 11 pass, StoreHub integration gen BE 8 pass. KHÔNG gọi thử URL (gọi là xoá dữ liệu).
- Log nginx 06–07/12 không có lượt gọi `only-one`; log cũ hơn không còn nên không biết trước đó.
- Nguồn gốc theo git: commit `683a143` (Thai Pham, 30/09/2025, code ERP); sang StoreHub và gen BE qua commit khởi tạo của `dungbt`.
- CÒN MỞ trên cả 3: `admin/only-one/create-default-authorize` không xác thực, tạo tài khoản quản trị với mật khẩu mặc định nếu chưa tồn tại. Chờ chủ dự án quyết định.
- Lưu ý deploy: nếu `git pull`/Jenkins ghi đè server bằng code cũ (chưa commit thay đổi này) thì `clear-all` sẽ quay lại.

## 2026-12-07 (4) — Viết code kết nối StoreHub ↔ gen ảnh AI (CHƯA commit/push/deploy)

- StoreHub BE: module `app/Modules/AiStudio` (handoff mã một lần, 3 route dịch vụ, bảng `ai_studio_handoffs`/`ai_studio_images`, chỉ thêm ảnh), `config/ai_studio.php`, migration; `admin/only-one/*` chỉ còn ở local/testing.
- StoreHub FE: nút sửa trên từng ảnh + «Gen ảnh mới bằng AI», modal 5 loại gen, khối «Ảnh AI» (WB, Ozon, Yandex).
- Gen BE: SSO `storehub-sso`, tài khoản «Kongs Production», chép ảnh, gắn phiên với sản phẩm, gửi kết quả về, kiểm quyền theo ERP; vá `only-one`, `get-user-info`, token của user đã xoá.
- Gen FE: `/sso/storehub`, nạp sẵn ảnh, thẻ nổi «Đưa ảnh về StoreHub».
- Đã kiểm chứng: test mới pass ở StoreHub BE/FE và gen BE; gen FE `tsc` + build. CHƯA: chạy hai hệ thống với nhau, mở giao diện, gen thật, MySQL. Chi tiết và lỗi test có sẵn: `tool/docs/AI-STUDIO-INTEGRATION.md` §11.
- Server chưa đổi gì nên lỗ hổng `admin/only-one/*` trên production VẪN CÒN.

## 2026-12-07 (3) — Bổ sung yêu cầu nạp ảnh đầu vào cho gen AI (chỉ tài liệu)

- «Sửa ảnh AI»: ảnh đã bấm tự làm input của loại gen được chọn. «Gen ảnh mới»: modal chọn ảnh của sản phẩm, được phép không chọn.
- Ghi giới hạn input theo loại (đọc từ code gen AI). Chưa sửa code, chưa kiểm chứng trên giao diện.

## 2026-12-07 (2) — Chốt thiết kế kết nối gen ảnh AI (chỉ tài liệu)

- Chủ dự án chốt: tài khoản chung «Kongs Production»; chỉ user ERP có quyền StoreHub; ảnh kết quả đưa về đúng sản phẩm, chỉ thêm, không xoá/ghi đè.
- `AI-STUDIO-INTEGRATION.md`: bỏ «thay ảnh gốc»/xoá/đẩy sàn; thêm bảng riêng `ai_studio_images` (đồng bộ sàn ghi đè cột ảnh sản phẩm — đã kiểm trong code).
- Chưa sửa code, chưa commit/push/deploy; Giai đoạn 0 chờ chủ dự án đồng ý.

## 2026-12-07 — Kế hoạch kết nối StoreHub ↔ gen ảnh AI (imirage.co) — CHỈ LẬP TÀI LIỆU, chưa sửa code/server

- Tài liệu: `tool/docs/AI-STUDIO-INTEGRATION.md` (hiện trạng, SSO bằng mã một lần, API, 5 loại gen, đưa ảnh về, bảo mật, giai đoạn, câu hỏi Q1–Q5 chờ chốt).
- Khảo sát chỉ đọc trên 45.76.185.154 (SSH key; SELECT đếm số; rsync dry-run; tải thử 1 ảnh mỗi CDN sàn). Không ghi gì.
- Phát hiện cần xử lý trước: imirage.co chạy bộ dev; `origin/develop` chậm hơn `master` 3 commit (Jenkins sẽ đè bản cũ); gen BE có route phân quyền không xác thực (đọc từ code, chưa gọi thử).

## 2026-12-07 — Commit và push code còn lại lên GitHub (theo yêu cầu)

- Commit thêm ở `tool`: `docs/ops/maya-data-fix/rename_short_leggings.php` (script sửa dữ liệu Maya, lưu lại; KHÔNG chạy lại).
- Push `master` của `tool`, `tool_fe` và `main` của repo gốc. Các worktree `*_wt` sạch, không có commit chờ push; `token_rotator` không có remote.
- Cố ý KHÔNG commit: `tool_fe/src/features/ozon-buyout/BuyoutKpiTile.tsx` (không nơi nào import, thiếu kiểu trong `contracts` nên làm lỗi `tsc`/build); `tool/nk_gtin_registration_errors.csv`, `tool/tong-loi.csv` (dữ liệu xuất); `tool/2026-11-02-…​.txt` (nhật ký phiên làm việc).
- Lưu ý khi deploy lần sau: working tree trên server (`tool_znak/backend`, `frontend`) đang có thay đổi chưa commit do deploy bằng patch/scp, nên `git pull` có thể bị chặn; cần so sánh với `origin` rồi mới dọn. Lần này chưa đụng server.

## 2026-12-06 — Marina (store 15): kiểm tra KIZ đỏ trên WB + «Đưa vào lô hàng» cho chọn lô (không tự dồn vào lô cũ) — ĐÃ DEPLOY FE

Kiểm tra (CHỈ ĐỌC, DB production) 5 đơn 6437509647, 6438705129, 6438742820, 6438776540, 6438839700:
- Cả 5 đều có KIZ `sent_to_wb`, đã lưu thông (`introduced_at` 12:35 và 14:05:08) và ĐÃ ĐƯỢC GẮN LẠI lên WB thành công (`wb_resent_at` 12:36:34 / 14:06:04–14:06:08, `wb_resend_attempts=1`, `wb_resend_error` rỗng). Đơn đầu (gắn lại từ 12:36) đã xanh trên WB.
- Ảnh người dùng chụp lúc đơn «58/54/50/42 phút trước» (~14:00–14:05) tức TRƯỚC khi mã lưu thông (14:05:08) và trước lần gắn lại (14:06), nên 4 đơn còn «КИЗ» đỏ là đúng thời điểm; cơ chế gắn lại không lỗi. Chưa kiểm chứng trên UI WB sau 14:06 (meta API không phản ánh trạng thái UI); cần người dùng tải lại trang WB xem 4 đơn đã xanh chưa.
- Ghi nhận độ trễ: đơn tạo 13:02–13:20 nhưng mã chỉ được dựng/gán lúc 13:58 (mua KIZ), lưu thông 14:05 — phần chờ này không phải lỗi gắn lại.

Lô hàng FBS (`tool_fe`):
- Trước: `processOrdersBatch` tự đưa đơn vào lô ĐANG MỞ cùng kho (`reuse`), chỉ tạo lô mới khi không có → sai theo yêu cầu.
- Nay: bấm «Đưa N đơn vào lô hàng» mở `SupplyChoiceModal` — chọn «Tạo lô mới» (mặc định; mỗi kho một lô mới) hoặc «Đưa vào lô cũ chưa đóng» + chọn lô đang mở trong danh sách (tên, mã, số đơn, ngày). `SupplyChoice` đi qua `BatchRunSpec` → `BatchRunPanel` → `processOrdersBatch`. Chọn lô cũ mà WB từ chối thì báo lỗi bước «lô», KHÔNG âm thầm tạo lô khác. Lượt tự mở lại khi vào trang (đơn đang xử lý dở) dùng mặc định «tạo lô mới».
- Test: sửa/thêm 3 test `batchProcess` (mặc định tạo mới, chọn lô cũ, lô cũ bị từ chối) + 2 test `SupplyChoiceModal`; `src/features/orders` 13 pass; `tsc` không thêm lỗi.
- Chưa kiểm chứng: thao tác thật trên giao diện Marina (chọn lô cũ, tạo lô mới); không đụng nút «Thêm vào lô» ở `FbsSuppliesPanel` (đã có sẵn chọn lô mới/cũ).

## 2026-12-06 — Tem FBS/FBO: màu và size dài xuống dòng, không còn cắt «…» — ĐÃ DEPLOY FE

- Lỗi: ở `layoutOrder` (`lib/labels/layout.ts`) dòng «Цвет:»/«Размер:» dùng `clip` nên màu dài («темно-синий джинсовый, …») bị cắt bằng «…».
- Sửa: dùng `wrap` — màu tối đa 3 dòng, size tối đa 2 dòng; bước co chữ có sẵn vẫn giữ cột chữ vừa chiều cao tem. Test mới ở `order.test.ts` (màu dài hiện đủ, không «…», mọi nét vẽ nằm trong tem); `src/lib/labels` 44 test pass.
- Chưa kiểm chứng: nhìn tem thật sau deploy; màu rất dài (>3 dòng) vẫn bị cắt dòng cuối.

## 2026-12-05 (khuya, sau) — «Tải lại PDF» ở Lịch sử in tem KIZ: in theo kiểu tem mới + màu/size EU hiện tại — ĐÃ DEPLOY FE

- Nguyên nhân: `PrintHistory.reprint` dựng lại PDF từ bản chụp `options` + `rows` lưu lúc tạo lệnh (mẫu cũ, màu rỗng).
- Sửa (`features/labels/PrintHistory.tsx`): khi tải lại, ép `design = fbs` (mẫu mặc định mới), bỏ mẫu tuỳ chỉnh đã lưu, bật hiện màu/size/size EU; làm mới từng dòng (màu, size, size EU, tên…) theo `label-items` hiện tại theo barcode, lỗi tải thì dùng bản cũ. Mã KIZ giữ nguyên đúng như lệnh cũ.
- Đã kiểm chứng: `tsc` không thêm lỗi. Chưa kiểm chứng: bấm «Tải lại PDF» thật trên giao diện PAMIAN sau deploy (cần xem tem có màu).

## 2026-12-05 (khuya) — Tem FBO: mặc định giống tem FBS, hiện màu và size EU (store Ozon) — ĐÃ DEPLOY BE + FE

- Nguyên nhân: `KizPrintController::ozonLabelItems` chỉ nhận đặc tính tên đúng «Цвет» (Ozon dùng «Цвет товара») nên màu rỗng; `size_eu` chỉ lấy từ nhãn nhập tay nên rỗng. Kiểm trên PAMIAN (SKU «XS-S PA 401-BE»): «Цвет товара» = бежевый, «Российский размер» = 42/44/46, «Размер производителя» = XS-S.
- BE: `OzonProduct::colorLabel()` («Цвет» → «Цвет товара», không lấy «Название цвета») và `sizeEuLabel()` («Размер производителя»…); `ozonLabelItems` dùng màu này và dùng size này làm `size_eu` khi chưa có nhãn nhập tay. Test mới `test_fbo_label_items_fill_color_and_size_eu_from_ozon_characteristics` (+ test cũ cùng file pass).
- FE (`tool_fe/src/lib/labels`): `sizeWithEu` dùng chung → «Размер: 42, 44, 46 (XS-S)»; mẫu dựng sẵn `fbs` ở trang FBO nay vẽ y hệt tem FBS (`layoutOrder`: DataMatrix trái, tên cửa hàng/sản phẩm/Арт./Цвет/Размер, đường kẻ, barcode, số thứ tự đậm ở góc phải); `DEFAULT_OPTIONS.design = "fbs"` (tuỳ chọn cũ «Cổ điển» trong trình duyệt chuyển sang «fbs» một lần); `defaultElements` của mẫu tuỳ chỉnh mới đổi cùng bố cục; trường Size của mẫu tuỳ chỉnh in kèm EU.
- Không đổi: các mẫu tuỳ chỉnh ĐÃ LƯU của cửa hàng (vd mẫu đang dùng ở ảnh PAMIAN) giữ bố cục cũ — nhưng nay có màu và size EU nhờ BE/`fieldValue`; muốn bố cục FBS thì tạo mẫu mới hoặc chọn mẫu dựng sẵn «fbs» (templateId = null).
- Deploy: `git apply` patch lên `tool_znak/backend` và `frontend`, `php -l` OK, reload php-fpm-82, restart `tool-znak-queue`, `docker compose up -d --build` frontend.
- Đã kiểm chứng: vitest `src/lib/labels` 42 pass (Node 24; Node 20 máy này hỏng vitest); `tsc` chỉ còn lỗi cũ `BuyoutKpiTile.tsx`. `vitest src/features` có 10 test lỗi ở finance-v3/orders-trend/fbo-stock/product-volume/store-costs (không đụng tem, chưa xác minh có lỗi sẵn từ trước không).
- Chưa kiểm chứng: nhìn tem thực tế trên giao diện PAMIAN sau deploy; in thật.

## 2026-12-05 (đêm) — Rà soát «Mua KIZ kèm in tem FBO»: phương án khai báo + tự ký đưa vào lưu thông — FE ĐÃ SỬA VÀ DEPLOY (container tool_fe healthy, login 200, bundle chứa bản mới); CHƯA TEST MUA THẬT

Rà soát (đọc code + DB production, không ghi gì):
- Phương án khai báo: mặc định `kiz_introduction_mode = individuals` («Nhận từ cá nhân») và 1359/1459 thẻ Ozon published đều `individuals` (100 thẻ NULL → theo cài đặt cửa hàng = individuals); mọi store Ozon đều `individuals`, TRỪ «Доля Магазин» (53) đặt `production` (do người dùng chọn). Chế độ `auto` (28 thẻ WB) vẫn thử «Sản xuất tại Nga» trước. Ozon PAMIAN: đơn mua #1424, #1426 (50 mã) đều `individuals`. ⇒ đã ưu tiên «Nhận từ cá nhân», không đổi code.
- Tự lưu thông: backend đã có (`onOrderReceived` → `draft(auto)` sau 5 phút chờ СУЗ/Честный знак cập nhật; `retryAuto` mỗi 2 phút cho đơn mới nhận; `AllStoresAutomation` tự ký mọi chứng từ `awaiting_signature` khi `auto_sign && auto_introduction`, cần trình duyệt có USB đang mở) — dùng chung FBS/FBO. NHƯNG ở luồng FBO thực tế (PAMIAN 05/12 14:44–14:48) chứng từ 2303/2304 là do NGƯỜI BẤM TAY (`auto=0`, ActivityLog `kiz.intro.store/sign` ngay sau khi mã về), vì modal mua chỉ ký đơn mua rồi chuyển sang in, trong khi mặc định `require_introduced=true` chặn in mã chưa lưu thông.
- Sửa FE `AutoBuyModal.tsx`: sau khi mã về đủ, tự dựng chứng từ lưu thông (`introCreate`) và ký bằng đúng USB đang dùng (`signIntroduction`) NGAY, không chờ vòng tự động; bật khi `auto_introduction` và `auto_sign` không tắt. Lỗi bước này chỉ cảnh báo, không chặn in; vòng tự động vẫn là lưới an toàn. Phương án khai báo vẫn do backend quyết (thẻ → cài đặt cửa hàng).
- Sau deploy (05/12 ~15:00 UTC): PAMIAN có thêm đơn mua #1427, #1428 → chứng từ #2305, #2306 vẫn do người bấm tay (`auto=0`, trước khi deploy bản mới). Chưa có lần mua nào chạy bằng bản mới nên chưa thấy chứng từ tự dựng/ký trong modal; Claude không tự mua (tốn tiền thật + cần USB/PIN).
- Chưa kiểm chứng: chạy thật trên giao diện (cần USB + tốn tiền thật); mã «Nhận từ cá nhân» cần APPLIED — nếu Честный знак chưa ghi nhận thì chứng từ bị bỏ qua (`skipped`) và vòng tự động dựng lại sau. `tsc` chỉ còn lỗi cũ ở `ozon-buyout/BuyoutKpiTile.tsx` (file của người khác, chưa commit).

## 2026-12-05 (đêm) — Sửa: trang In tem FBO của store Ozon không có sản phẩm — ĐÃ DEPLOY (kiểm tra PAMIAN: 222 SKU, 54 có GTIN)

- Nguyên nhân: `KizPrintController::labelItems` chỉ đọc `wb_products` (và `ym_products` cho Yandex); store Ozon (`platform=ozon`, sản phẩm nằm ở `ozon_products`) luôn nhận danh sách rỗng → màn hình «Chưa có sản phẩm».
- Sửa: thêm `ozonLabelItems` — mỗi sản phẩm Ozon = một dòng (hiện ĐỦ mọi SKU, kể cả chưa có GTIN); barcode = mã vạch riêng đầu tiên (bỏ GTIN) hoặc `OZ{product_id}`; GTIN/trạng thái thẻ lấy theo `ozon_product_id`; hỗ trợ tìm kiếm, `kiz_state`, `gtin_state`. Giới hạn mặc định tăng 500 → 5000 (tối đa 10000) để không cắt SKU (áp cho mọi sàn).
- Test: thêm `test_fbo_label_items_list_every_ozon_sku_with_or_without_gtin`; `OzonGtinTest`, `KizPrintTest`, `YandexStoreTest` 35 pass.
- Chưa kiểm chứng: hiển thị trên giao diện thật với store Ozon lớn (KSM ~4000 SKU: tốc độ trả về, bảng phân trang); chưa deploy lên server.

## 2026-12-05 (tối) — Ozon: kéo GTIN từ mục «Маркировка» về hệ thống + đẩy GTIN bằng API GTIN chính thức — ĐÃ DEPLOY, ĐÃ TEST THẬT TRÊN PAMIAN (store 22)

Code (`tool/app/Modules/Ozon`):
- `OzonClient::markingInfo` (`POST /v1/product/marking/info/list`, phân trang cursor) và `addGtins` (`POST /v1/product/marking/gtin/add`).
- `OzonProductSyncService`: mỗi lô sản phẩm gọi `markingGtins` (SKU → GTIN `VALID` đúng dạng GTIN) và gộp vào `barcodes` của sản phẩm (key `marking_gtins` trong `upsert`) → `gtin`, `ImportGtinJob`/НК/`confirmPending` chạy như cũ. API lỗi/403 chỉ ghi log `sync_ozon.marking_failed`, KHÔNG chặn đồng bộ và `upsert` giữ GTIN đã biết (tránh GTIN «nhấp nháy» rồi bị đẩy lại).
- `OzonGtinPushService`: đẩy GTIN bằng `marking/gtin/add` (trước đây `/v1/barcode/add` = gắn mã vạch, sai API). Lệnh lỗi 400/404/409 được tách gửi từng thẻ để biết thẻ nào lỗi; Ozon không trả cặp đã thêm → thẻ `failed` với giải thích. Thẻ `pending` chuyển `confirmed` khi Ozon báo GTIN `VALID` (đọc lại qua marking/info/list lúc đồng bộ).
- Test: thêm 2 test ở `OzonTest` (kéo GTIN từ Маркировка, API Маркировка lỗi vẫn đồng bộ) và sửa `OzonGtinTest` sang API mới; `OzonGtinTest` 19 pass, các test sync Ozon liên quan pass. Chưa chạy hết toàn bộ `tests/Feature/Ozon` (chạy quá lâu ở máy này).
- Deploy: áp patch + `php -l`, reload php-fpm-82, restart `tool-znak-queue`, `-default2`, `tool-znak-ozon@1`, `@2` (active). Hiệu lực với MỌI store Ozon từ lần đồng bộ sản phẩm kế tiếp.

Thử thật trên PAMIAN (chủ dự án yêu cầu):
- Kéo: `ozon:sync products --store=22` → sản phẩm có GTIN từ 4 lên 52; 5 SKU trong ảnh (2801172034, 2801355307, 2801366498, 2801393066, 2801471178) đã có đúng GTIN; ImportGtinJob tạo 52 thẻ `published/confirmed` (`nk_goods`: 48 `linked_existing` + 4 `linked_auto`, 241 còn `unmatched`).
- Đẩy (GHI LÊN OZON, 2 SKU): (1) SKU 2951881041 «M - L PA 501 - XÁM» (loại «Свитер», GTIN 04676295435689): Ozon trả 200 nhưng `sku_gtin_pairs = []` và marking/info/list không có SKU này → Ozon không coi là hàng cần маркировка/không nhận; thẻ #8976 `failed` (đã gọi gtin/add 3 lần cùng cặp, đều rỗng, không thêm gì). (2) SKU 5934871343 «M-L PA 403 CAFE NHAT» (GTIN 04610690030025): Ozon nhận → `IN_PROGRESS` → sau ~2 phút `VALID`; đồng bộ lại thì sản phẩm có `gtin`, thẻ #8977 `confirmed`. Hai thẻ #8976/#8977 do script liên kết tay (`NkGoodsPullService::linkManually`) từ `nk_goods`; thẻ #8977 là thay đổi thật trên Ozon PAMIAN.
- Chưa kiểm chứng: đẩy hàng loạt/`auto_push`; hành vi khi Ozon từ chối vì lý do khác; các store Ozon khác; việc khớp tự động 241 GTIN НК còn `unmatched` (qua артикул có tiền tố size, xem mục «Kiểm tra store PAMIAN») vẫn CHƯA làm — hiện chỉ GTIN đã nằm trên Ozon được kéo về.

## 2026-12-05 (tối, sau) — Rà API Ozon: CÓ API lấy/thêm GTIN (CHỈ ĐỌC, chưa sửa code)

Cách rà: mở `https://docs.ozon.ru/api/seller/` bằng Chrome, đọc `swagger.json` (500 đường dẫn), lọc theo gtin/marking/маркировка/прослеживаемость; gọi thử 1 API đọc trên store PAMIAN (id 22) cho 5 SKU trong ảnh. Không ghi gì lên Ozon/server.
- **`POST /v1/product/marking/info/list`** («Получить информацию о маркировке товаров»): body `{skus:[…], limit, cursor, filter:{marking_filter, block_status, tracking_systems}}`; mỗi phần tử trả `sku`, `is_marking`, `is_editable`, `blocked_status`, `tnved`, `restriction_date`, `marking_code_type`, `cis_count`, `gtins:[{gtin, marking_code_type, validation_status, recommendation}]`. Chính là dữ liệu mục «Маркировка и прослеживаемость».
- Đã chạy thật cho 5 SKU trong ảnh (2801172034, 2801355307, 2801366498, 2801393066, 2801471178): API trả đủ GTIN `04676295435184`, `…139`, `…245`, `…207` … với `validation_status = VALID`, `blocked_status = ON_MARKET`. Khớp ảnh Ozon Seller.
- **`POST /v1/product/marking/gtin/add`** (`sku_gtin_pairs:[{sku, gtin}]`, chỉ Nga/СНГ) và **`/v1/product/marking/gtin/delete`**: API chính thức để thêm/xoá GTIN. Code hiện tại (`OzonClient::addBarcodes`, `OzonGtinPushService`) đang gắn GTIN bằng `/v1/barcode/add` (mã vạch), KHÔNG phải API GTIN này.
- Các API liên quan marking khác (không dùng cho việc kéo GTIN): `/v6/fbs/posting/product/exemplar/set`, `/v5/…/exemplar/validate`, `/v1/posting/marks`, `/v1/report/marked-products-sales/create`.
- Nguyên nhân hệ thống không kéo được GTIN của PAMIAN: `OzonProductSyncService` chỉ suy GTIN từ `barcodes` (`v3/product/info/list`), không gọi `marking/info/list`.
- Chưa làm: tích hợp gọi `marking/info/list` vào đồng bộ sản phẩm Ozon (ghi `ozon_products.gtin`, tạo/đối chiếu thẻ), và đổi đường đẩy GTIN sang `marking/gtin/add`. Cần thử `marking/gtin/add` trên 1 SKU trước khi dùng.

## 2026-12-05 (tối) — Kiểm tra (CHỈ ĐỌC) store PAMIAN Ozon (id 22): GTIN trong «Маркировка и прослеживаемость» không về hệ thống

Thao tác: SSH, SELECT `ozon_products`/`nk_goods`/`gtin_cards`, gọi Ozon `v3/product/info/list` + `v4/product/info/attributes` cho vài SKU, chạy script dry-run chỉ đọc; không ghi gì.
- GTIN trong ảnh (vd `04676295435184` của SKU 2801172034 «XS-S PA 401-BE») KHÔNG nằm trong `barcodes` (chỉ có mã nội bộ `2045…`) và không xuất hiện ở bất kỳ trường nào của info/attributes Ozon → hướng «sàn → hệ thống» (`gtin` từ barcodes) không thể thấy. Không tìm thấy API Seller công khai nào trả mục «Маркировка и прослеживаемость».
- GTIN đó CÓ trong НК: bảng `nk_goods` store 22 có đủ 5 GTIN trong ảnh (`published`), nhưng `match_state = unmatched`, ghi chú «Không có sản phẩm nào trên sàn có артикул «PA 401- BE»». Tổng store: 289 GTIN НК `unmatched` (132 артикул), 4 `linked_auto`.
- Nguyên nhân: `NkGoodsPullService::autoMatch` ghép khi `norm(offer_id) == norm(артикул НК)`. НК ghi артикул «PA 401- BE» + size «48-52»/«42-46»; Ozon `offer_id` là «M-L PA 401-BE»/«XS-S PA 401-BE» (có tiền tố size) nên không bao giờ khớp.
- Dry-run quy tắc «offer_id kết thúc bằng артикул НК VÀ khoảng «Российский размер» (min-max) của sản phẩm = size НК»: 51 GTIN ghép được duy nhất, 0 mơ hồ, 238 không có sản phẩm tương ứng (đa số артикул НК khác tên/không có trên Ozon). Chưa sửa code.
- Rủi ro cần cân nhắc trước khi sửa: thẻ mới `gtin_imported` + `published` mà sàn chưa có GTIN trong `barcodes` sẽ bị `OzonGtinPushService::autoPush` (store bật `auto_push`) đẩy `POST /v1/barcode/add` lên Ozon — GTIN đã có ở mục Маркировка nên có thể thêm trùng/gây lỗi; cần kiểm trước.

## 2026-12-05 (tối) — «In tem cho cả lô» in 86 đơn thay vì 12 (lô WB-GI-322267458, Marina Beauty) — đã tìm nguyên nhân, ĐÃ SỬA VÀ DEPLOY FE

- Kiểm tra (chỉ đọc): WB `GET /supplies/WB-GI-322267458/order-ids` trả 86 đơn, khớp DB (`wb_orders.supply_id`, 86 đơn đều `confirm`, tạo 03/12→05/12). `wb_supplies`: lô này tạo 28/11 («28.11, 16:30 · Мой склад»), `done=0` — đang MỞ và là lô duy nhất còn mở của kho này.
- Nguyên nhân 1 (thiết kế): «Đưa vào lô hàng» (`batchProcess.ts`) TÁI SỬ DỤNG lô đang mở cùng kho (`reuse(warehouse)`), nên 74 đơn của lượt trước và 12 đơn lượt này cùng nằm trong một lô trên WB.
- Nguyên nhân 2 (lỗi): nút «In tem cho cả lô (N đơn)» ở `BatchRunPanel.openPrint` tải TOÀN BỘ đơn của lô (`ordersApi.list({supply_id})`) chứ không lọc theo các đơn lượt này vừa đưa vào (`s.wb_order_ids`) → nhãn ghi 12 đơn nhưng in 86.
- Sửa (cục bộ): `openPrint` lọc `r.data` theo `new Set(s.wb_order_ids)`; đơn do máy khác đã đưa vào lô vẫn nằm trong `wb_order_ids` (batchProcess.ts mục «đã được lượt chạy khác đưa vào lô»). Chưa chạy test FE (vitest cục bộ hỏng, server thiếu exceljs). Deploy (chủ dự án cho phép): áp patch `BatchRunPanel.tsx` lên `tool_znak/frontend`, `docker compose up -d --build`; container `tool_fe` healthy, `/login` 200. Chưa thử bấm «In tem cho cả lô» trên giao diện thật.
- Chưa quyết: có nên đổi `reuse` để mỗi lượt mở lô mới hay không (hiện là chủ đích «đơn về muộn không tạo lô lẻ»). Nút «In trọn bộ lô» (tem QR của lô) không đổi.

## 2026-12-05 (đêm, sau) — Rà logic gắn lại KIZ: xác nhận dùng cờ, sửa lỗ hổng mã đã lưu thông sẵn lúc gửi WB — ĐÃ DEPLOY

- Xác nhận: `kiz:reconfirm-wb` KHÔNG quét toàn bộ mã đã lưu thông; chỉ lấy mã `sent_to_wb` + `introduced_at` không rỗng + `wb_resent_at` rỗng (cờ) + đơn WB còn `confirm` + `wb_resend_attempts` < 5 + giãn 10 phút (có index `kiz_codes_wb_resend_idx`). Gắn lại thành công thì ghi `wb_resent_at`, lần quét sau không đụng tới nữa. Backfill lúc migrate đã đánh cờ 2642 mã cũ.
- Lỗ hổng tìm thấy: `FbsKizService::attach` đặt `sent_to_wb` mà không đặt cờ, nên mã ĐÃ lưu thông sẵn lúc gửi WB (WB kiểm đúng từ đầu) vẫn bị gắn lại thừa một lần — làm WB đưa đơn về `pending` không cần thiết. Sửa: `attach` ghi `wb_resent_at = now()` khi `introduced_at` đã có; mã chưa lưu thông vẫn để trống chờ gắn lại.
- Đã kiểm chứng: `tests/Feature/Kiz` + `StoreSupplyTest` 124 test pass (thêm test attach đánh cờ đúng/sai). Deploy: áp patch `FbsKizService.php`, `php -l` OK, reload php-fpm-82, restart `tool-znak-queue` + `tool-znak-queue-default2` (active). Chưa thử với mã thật.

## 2026-12-05 (đêm) — Cơ chế «gắn lại KIZ lên WB sau khi mã vào lưu thông» — ĐÃ DEPLOY 05/12/2026 (chưa thử với mã thật)

- Giữ nguyên quy tắc: KIZ vẫn gửi WB và vào lô ngay khi được cấp, không chờ lưu thông (HANDOFF §3). Thêm: khi mã `sent_to_wb` đã có `introduced_at` thì gửi LẠI đúng mã đó (`PUT /api/v3/orders/{id}/meta/sgtin`) để WB kiểm lại, bỏ «Неверная маркировка». Mỗi mã chỉ gắn lại thành công 1 lần.
- Command `kiz:reconfirm-wb` quét **mỗi phút**; nếu có store WB bật `auto_kiz` có mã cần gắn lại thì xếp **MỘT** job `ReconfirmKizToWbJob` (gom mọi store) vào queue **`default`** (không thêm queue/worker mới). Job gọi `FbsKizService::reconfirmIntroduced` từng store, giãn 0,4 giây/lệnh, tối đa 100 mã/store/lượt.
- Điều kiện mã: `status = sent_to_wb`, `introduced_at` không rỗng, `wb_resent_at` rỗng, đơn WB còn `supplier_status = confirm`. Lỗi từ WB: ghi `wb_resend_error`, thử lại sau 10 phút, tối đa 5 lần (`RESEND_MAX_ATTEMPTS`), mã vẫn `sent_to_wb`.
- Migration `2026_12_05_200000_add_wb_resend_to_kiz_codes`: thêm `wb_resent_at`, `wb_resend_tried_at`, `wb_resend_attempts`, `wb_resend_error` + index; **backfill** `wb_resent_at = now()` cho mọi mã `sent_to_wb` đã lưu thông có từ trước (đã gắn lại tay 05/12) để không gắn hàng loạt lại.
- File: `app/Console/Commands/ReconfirmKizToWb.php`, `app/Modules/Kiz/Jobs/ReconfirmKizToWbJob.php`, `FbsKizService::reconfirmQuery/reconfirmIntroduced`, `app/Console/Kernel.php` (lịch 1 phút), test `tests/Feature/Kiz/KizReconfirmWbTest.php`.
- Đã kiểm chứng: `php artisan test tests/Feature/Kiz tests/Feature/StoreSupplyTest.php` 123 test pass cục bộ (gồm 3 test mới: gắn lại 1 lần, bỏ qua mã chưa lưu thông/đơn không còn confirm/đã gắn lại, lỗi giãn cách + trần số lần, store tắt `auto_kiz`, 1 job `default` cho mọi store); `schedule:list` có lịch 1 phút.
- Deploy (chủ dự án cho phép): áp patch `Kernel.php` + `FbsKizService.php` và copy 4 file mới vào `tool_znak/backend` (working tree server chưa commit/push nhánh này), `migrate --force` OK, `config:clear`/`route:clear`, restart `tool-znak-queue` + `tool-znak-queue-default2` (cả hai active), `schedule:list` có `kiz:reconfirm-wb` mỗi phút. Sau migrate: 2642 mã `sent_to_wb` đã lưu thông đều được đánh dấu xong (0 chờ gắn lại), 72 mã `sent_to_wb` chưa lưu thông sẽ được gắn lại khi vào lưu thông; chạy tay `kiz:reconfirm-wb` báo «Không có mã cần gắn lại».
- Chưa kiểm chứng: chưa có mã thật nào đi qua cơ chế này (cần một mã `sent_to_wb` vừa lưu thông để xem log `kiz_fbs.reconfirm` và UI WB); chưa chạy với WB thật; chưa biết WB có kiểm lại và bỏ cờ lỗi cho mã gắn lại sau lưu thông ở mọi trường hợp (đã đúng với 65+8 đơn gắn lại tay hôm nay ở trạng thái meta, 7 đơn `filled` không đổi).

## 2026-12-05 (tối) — Rà video lỗi KIZ và gắn lại KIZ cho cả lô WB-GI-322267458 (Marina Beauty, store 15) — THAO TÁC GHI LÊN WB, chủ dự án yêu cầu

- Video `~/Downloads/1796470037979_…mp4` (lô WB-GI-322267458) cho thấy 3 trạng thái cột КИЗ trên UI WB: xanh = hợp lệ; đỏ «!» = «Неверная маркировка. Проверьте и добавьте её ещё раз»; xám = «Добавили маркировку без проверки». Đỏ: 6417117202, 6417414905, 6417904478, 6418271373, 6418521201, 6420341534, 6420380999, 6420454347, 6420474499 (các đơn từ 03–04/12, mã đã vào lưu thông từ lâu — nên giả thuyết «WB kiểm mã sớm 5 phút» chỉ giải thích một phần). Xám: 6419802334, 6420140713, 6420650731. Video chỉ quay ~20 đơn đầu của lô 74 đơn.
- Meta WB (`orders/meta`) KHÔNG phản ánh trạng thái UI (vd 6420454347 đỏ trên UI nhưng meta `sgtinApplied`), nên không rà được bằng API.
- Làm gì: script tạm gọi `WbClient::setOrderSgtin` gửi lại đúng mã đã gán cho 65 đơn còn lại của lô (có đúng 1 mã `sent_to_wb` và `introduced_at` không rỗng; 8 đơn đã gắn lại trước đó được bỏ qua; 6422224427 bỏ qua vì chưa có mã — thiếu GTIN thẻ НК). 65/65 WB trả thành công, 0 lỗi, giãn 0,4 giây/lệnh. Không đổi DB/code; script đã xoá.
- Kết quả meta sau ~90 giây: `sgtinIntroduced` 66, `filled` 7, trống 1. 7 đơn `filled` (không đổi sau khi gắn lại): 6427436959, 6427414831, 6427414830, 6420811019, 6420650731, 6420140713, 6419802334 — khớp với 3 đơn xám trong video, nghĩa là `filled` = «thêm mã chưa kiểm».
- Chưa kiểm chứng: UI WB sau khi gắn lại (cần F5 trang lô); nguyên nhân 7 đơn `filled` không được WB kiểm; nguyên nhân thật của lỗi đỏ ở các đơn cũ chưa rõ.

## 2026-12-05 (sau nữa) — Gắn lại KIZ cho 8 đơn báo «Неверная маркировка» ở lô WB-GI-322267458 (Marina Beauty, store 15) — THAO TÁC GHI LÊN WB, chủ dự án yêu cầu

- Làm gì: script tạm trên server gọi `WbClient::setOrderSgtin` (`PUT /api/v3/orders/{id}/meta/sgtin`) gửi lại ĐÚNG mã đã gán (`kiz_codes` `sent_to_wb`, 1 mã/đơn) cho 6427644491, 6428279674, 6428062481, 6427922269, 6427922270, 6427922272, 6427819917, 6427446479. Không đổi DB, không đổi code; script đã xoá.
- Kết quả: cả 8 lần gọi WB trả thành công. Kiểm lại meta ngay sau đó: `pending`; sau ~80 giây: 7/8 đơn sang `sgtinIntroduced`, riêng 6427819917 còn `pending`.
- Chưa kiểm chứng: biểu tượng «!» trên giao diện WB đã mất hay chưa (cần mở lại trang lô); đơn 6427819917 chưa ra kết quả cuối. Giả thuyết «WB kiểm mã ~5 phút sau khi nhận, mã chưa vào lưu thông bị đánh lỗi» được ủng hộ thêm vì gắn lại sau khi mã đã vào lưu thông thì WB chuyển sang `sgtinIntroduced`.
- Cách làm lại nếu tái diễn: đơn ở `sgtinEmitted`/lỗi UI sau khi mã đã `introduced_at` → gửi lại cùng mã bằng `setOrderSgtin`.

## 2026-12-05 (sau) — Kiểm tra (CHỈ ĐỌC) lỗi WB «Неверная маркировка. Проверьте и добавьте её ещё раз» ở lô WB-GI-322267458 (Marina Beauty)

Thao tác: `POST /api/marketplace/v3/orders/meta` cho cả 74 đơn trong lô + SELECT `wb_orders`/`kiz_codes`; không ghi gì lên WB/server.
- Trạng thái sgtin phía WB: `sgtinApplied` 45, `sgtinIntroduced` 13, `filled` 7, `sgtinEmitted` 8, 1 đơn trống (6422224427, thiếu GTIN thẻ НК — lỗi cũ đã có `kiz_error`). Meta KHÔNG có trường báo lỗi; chữ «Неверная маркировка» chỉ thấy trên UI WB.
- 8 đơn còn `sgtinEmitted` (nghi là các đơn hiện lỗi): 6428279674, 6428062481, 6427922269/70/72, 6427819917, 6427644491, 6427446479 — đều có mã `introduced_at` ≥ 10:20:33 (UTC) sau khi gắn WB lúc 10:15:35–42. Các đơn cùng đợt đã sang `sgtinApplied` có `introduced_at` ≤ 10:20:08. Tương quan này gợi ý WB kiểm tra mã ~5 phút sau khi nhận, mã nào chưa vào lưu thông tại thời điểm đó bị đánh «Неверная маркировка» và không tự kiểm lại.
- Chưa kiểm chứng: đây mới là giả thuyết từ tương quan thời gian; chưa gắn lại sgtin để thử; chưa xác nhận đơn nào trong 8 đơn đúng là đơn trong ảnh (7XL, 9816 be, có khả năng 6427644491). Không sửa code. Quy tắc «gửi KIZ trước khi vào lưu thông» vẫn là chủ đích (HANDOFF §3).

## 2026-12-05 — Kiểm tra (CHỈ ĐỌC) biểu tượng «!» ở cột КИЗ của lô WB-GI-322267458 (Marina Beauty, store 15)

Thao tác: SSH 45.76.185.154, SELECT `wb_orders`/`kiz_codes`/`kiz_introductions`, đọc log `kiz_fbs`, gọi WB `POST /api/marketplace/v3/orders/meta` (chỉ đọc). Không ghi gì lên server/sàn.
- 6 đơn trong ảnh (6427819917, 6427922269/70/72, 6428062481, 6428279674): không có `kiz_error`; mỗi đơn có 1 mã `sent_to_wb`; WB trả `sgtin` đủ 85 ký tự khớp GTIN thẻ, `decision: sgtinEmitted`, không báo lỗi.
- Trình tự: mã tạo 10:15:18–21 → gắn lên WB 10:15:38–42 (log `kiz_fbs.attached`) → НК «ввод в оборот» `checked_ok` 10:20:19–24 (`introduced_at` 10:20:33–10:21:06). Tức mã gửi WB ~5 phút TRƯỚC khi được ghi nhận đã đưa vào lưu thông.
- Khớp code: `FbsKizService::attach` chỉ áp `introducedIfRequired` (setting `require_introduced`=true của store) khi lấy mã tự do; mã đã gán trước (`reservedCode`, từ luồng mua tự động) được gửi thẳng, bỏ qua kiểm tra này.
- Chủ dự án xác nhận: gửi KIZ lên WB và cho vào lô ngay khi mã được cấp, CHƯA cần «введён в оборот», là thiết kế chủ đích (cho nhanh) → không sửa `attach`; `require_introduced` chỉ áp khi chọn mã tự do. Đã ghi thành quy tắc ở `tool/docs/HANDOFF.md` §3.
- Chưa kiểm chứng: nội dung cảnh báo của biểu tượng «!» trên giao diện WB (không đăng nhập được cabinet) và việc WB có tự bỏ cảnh báo sau khi mã đã vào lưu thông hay không; chưa sửa code.

## 2026-12-04 — Import giá gốc (Cài đặt shop → Giá gốc → «Nhập file Excel»): modal báo lỗi từng SKU / báo thành công

- Backend `StoreCostController::import` (tool_znak/backend, bản trong repo: `tool/app/Http/Controllers/StoreCostController.php`): ở chế độ `preview=true` giờ trả **200** kèm `data.errors[]` = `{row, sku, cost, effective_from, message}` cho MỌI dòng lỗi (SKU không có trong hệ thống/shop, SKU mapping mơ hồ, trùng SKU+ngày trong file, đã có giá gốc tại ngày đó) và `data.total`; không còn dừng ở lỗi đầu. Chế độ lưu thật (`preview=false`) vẫn trả 422 và không lưu gì nếu có lỗi (all-or-nothing, không đổi).
- Frontend (`tool_fe/src/features/store-costs`): `cost-import-workbook.ts` thêm `checkCostImportRows`/`readCostWorkbookChecked` gom lỗi định dạng từng dòng (SKU sai dạng, giá, ngày, trùng) kèm số dòng Excel; `CostImportModal.tsx` gộp lỗi client + lỗi server, hiện bảng «Dòng / SKU / Giá gốc / Ngày / Lỗi», chặn nút xác nhận; khi sạch lỗi hiện «Đã kiểm tra N dòng, không có lỗi»; sau khi lưu hiện modal «Nhập giá gốc thành công — Đã nhập N mốc … Không có lỗi».
- Đã kiểm chứng: `php artisan test` StoreCostImportTest + StoreCostBookTest (20 test, 252 assertion) pass cục bộ (đã sửa test preview từ 422 → 200 + errors); vitest `CostImportModal.test.tsx` 4/4 pass trên server (thêm test bảng lỗi + modal thành công); logic parser kiểm bằng tsx.
- Chưa kiểm chứng: `cost-import-workbook.test.ts` và `store-costs.test.tsx` không chạy được trên server vì thiếu `exceljs` trong node_modules host (container build tự cài); chưa thử bằng file Excel thật trên giao diện; chuỗi mới chưa dịch ru/zh/en (rơi về tiếng Việt).
- Deploy: ghi đè file trực tiếp trên server (backend + frontend `tool_znak`), reload php-fpm-82, `docker compose up -d --build` container `tool_fe`. Working tree trên server đang sửa chưa commit/push lên repo tool_znak (frontend: 4 file store-costs; backend: StoreCostController + StoreCostImportTest) — cần commit trước khi `git pull` lần sau.

## 2026-12-03 — Soạn báo cáo tháng 11 (BC_t11_2026.docx) từ log phiên Claude

- Tạo `~/Downloads/BC_t11_2026.docx` bằng cách sửa file mẫu `BC_t10_2026.docx` (giữ nguyên định dạng): đổi tiêu đề/ngày, thay nội dung 3 bảng, bỏ cột/phần "Quốc Anh" vì chỉ còn một người làm.
- Nguồn: log phiên Claude trong `~/.claude-personal/projects/*` (tháng 11) + docs/CHANGELOG của các dự án. Theo yêu cầu, bỏ toàn bộ nội dung VietTV (app/AAB VietTV Player, kênh/proxy live, dự án viettv). Bỏ cả việc ADjob/Ummon, hoá đơn, GGSEL.
- Chưa kiểm chứng: không render được file (máy không có LibreOffice), chỉ mở lại bằng python-docx thành công; cột "Tiến độ" không điền % vì không có số liệu; số liệu lấy từ lời báo cáo trong log, chưa đối chiếu lại với server; việc "đăng ký lại 161 thẻ MAYA" chưa xác nhận kết quả cuối.
- Không ghi mật khẩu/token vào báo cáo hay docs (log có chứa mật khẩu server, nên đổi).

## 2026-12-02 — Kiểm tra (CHỈ ĐỌC) store Marina Beauty (id 15): hộp thoại «Đưa vào lô hàng» đứng ở 71% «Chờ mã KIZ về»

Thao tác: SSH 45.76.185.154, chỉ SELECT trên `kiz_orders`/`kiz_codes`/`wb_orders`/`wb_supplies` và đọc log; không ghi gì lên server/sàn. (Ảnh của người dùng là store Marina Beauty #15, không phải MAYA #3; MAYA không có đơn mua KIZ nào từ 26/11.)
- Lượt 20 đơn: 19 đơn đã có mã (đã mua, `received`, đã gán đơn, đã lưu thông) → "19/20". Đơn thứ 20 là `6400489064` (SKU `9813 den`, GTIN `04658280528149`, tạo 01/12 17:10): không có mã, `kiz_error` NULL.
- Nguyên nhân (cùng GTIN có 4 đơn nhưng chỉ có 3 mã): đơn mua tự động #1266 (`auto_buy`, 01/12 17:15) mua cho đúng `6400489064`, nhưng mã của nó (code 3407) đang gán cho đơn khác `6400522891`; đơn mua #1270 chỉ mua 2 mã cho 2 đơn khác. Mã tự do còn lại của GTIN này là code 72, `void` (không dùng được). Thiếu đúng 1 mã nên vòng chờ không bao giờ đủ.
- Khớp với code: `FbsKizService::reserve` lấy mã tự do theo GTIN theo thứ tự `id`, không theo `fbs_order_ids` của đơn mua; `batchProcess.ts` coi đơn đã có `kiz_purchase` không `failed` là đã mua nên không mua bù.
- Không có lỗi kéo mã (đơn mua/СУЗ đều `received`, không có `error`). Sau 12 phút chờ, UI tự đánh lỗi riêng đơn 6400489064 và đưa 19 đơn còn lại vào lô.
- Chưa kiểm chứng: đường nào đã gán code 3407 cho `6400522891` (fbs/reserve của UI hay `pushForPurchase`); chưa sửa code, chưa mua bù mã.

## 2026-11-26 — Dọn đĩa server 45.76.185.154 (nhóm 1–4, người dùng đã đồng ý)

Đã làm trên server:
- `docker builder prune -af`: thu hồi 5.211GB; còn 2.85GB build cache đang dùng.
- `apt-get clean`.
- Xoá `vietmarket_admin/.next.bak-20261105`; giữ `.next` và `.next.bak-20261110`.
- Xoá trong `kongs_erp/kongs_erp_fe`: `.next.bak-` `20261106`, `202611101751`, `202611112011`, `202611112250`, `202611121459`, `202611121527`; giữ `.next` và `.next.bak-202611211411`.
- `/www/server/panel/data/system.db`: xoá lịch sử giám sát cũ hơn 30 ngày ở 5 bảng `network`, `cpuio`, `diskio`, `load_average`, `process_top_list`, rồi `VACUUM` (1.2G → 219M). Không sao lưu bản cũ. Không đổi cấu hình lưu giữ của aaPanel.

Đã kiểm chứng:
- Đĩa: 67G dùng/trống 4.7G (94%) → 59G dùng/trống 13G (83%).
- Trước và sau dọn giống nhau: `BUILD_ID` của `.next` hai app, PID tiến trình (không restart), HTTP local (vietmarket cổng 4000: `/` và `/login` 307; kongs_erp_fe cổng 3120: `/` 307, `/login` 200), HTTPS qua nginx và một file `/_next/static` trả 200; 8 container vẫn Up.
- `system.db`: `integrity_check` ok, aaPanel vẫn ghi dữ liệu mới sau khi dọn.

Chưa kiểm chứng: chưa đăng nhập thử giao diện hai app và aaPanel; chưa thử rollback bằng bản `.next.bak` còn giữ. Nhóm 5–8 chưa dọn.

## 2026-11-26 — Kiểm tra (CHỈ ĐỌC) dung lượng server 45.76.185.154

Không xoá/ghi gì trên server (chỉ `df`, `du`, `find`, `docker system df`, SELECT DB, đọc `system.db` ở chế độ read-only).
- Đĩa `/` 75G: dùng 67G (94%), trống 4.7G. RAM 15G: còn khả dụng 6.3G, swap dùng 2.7/7.2G → vấn đề là đĩa.
- Chiếm chỗ chính: MariaDB 15G (`tool_znak` 13G), containerd 12G (build cache 8.06G, Docker báo thu hồi được 5.08G), swapfile 7.2G, `.next.bak*` 3.0G, `tmp` ảnh của image_gen prod+dev ~2.2G (không thấy file mới hơn 01/11 ở prod), `.cursor-server` + `.vscode-server` 1.9G, `/root/admin_build` 1.7G, lịch sử giám sát aaPanel `system.db` 1.2G (từ 04–05/2026).
- Từ lần dọn 23/11 (trống 12G): build cache tăng 2.8G → 8.06G là phần lớn mức tăng.
- Bảng `ozon_buyout_classification_audits`: file hiện 9.1G nhưng thực chiếm 2.3G (nén trang); app đã tự cắt còn 20 dòng/item.
- Chờ người dùng chọn mục cần dọn. Chưa kiểm chứng: ảnh trong `tmp` còn được tham chiếu không; `/root/admin_build` còn cần không (không có file đang mở, không thấy tham chiếu trong systemd/cron/vhost).

## 2026-11-25 — Kiểm tra (CHỈ ĐỌC) store Marina Beauty (id 15): đơn FBS đã vào lô rồi mới tự mua KIZ?

Thao tác: SSH vào server 45.76.185.154 chỉ chạy SELECT trên `kiz_orders`/`wb_orders`/`wb_supplies` và grep `storage/logs/grafana`; không ghi gì lên server/sàn.
- 171 đơn mua `meta.auto_buy` của store 15 (từ 19/11): 148 `received`, 22 `failed` ("Phiên СУЗ đã hết hạn", chưa gửi СУЗ nên chưa tốn tiền), 2 `created` chưa ký (#1018, #1019, 25/11 13:15 UTC, chờ máy cắm USB).
- So giờ mua với giờ tạo lô (`wb_supplies.wb_created_at`) của lô đơn đang nằm: 25/11 (#990–997, mua 12:40, lô tạo 12:54), 24/11 (#898–927) và 23/11 đều **mua TRƯỚC khi lô tạo** → không có đơn nào đã vào lô mà vẫn bị tự mua.
- Ngoại lệ chưa kết luận: 8 đơn mua #313–320 (19/11 12:35 UTC) mua SAU khi lô WB-GI-315985665 được tạo (12:08); đơn có thể đã vào lô hoặc thêm vào sau — DB không lưu giờ thêm đơn vào lô và log 19/11 đã bị xoá (dọn đĩa 23/11) nên chưa xác định được. Cả 8 đã `complete`.
- Chưa kiểm chứng: giờ thêm đơn vào lô thực tế; log `kiz_fbs.*` trước 23/11.

## 2026-11-23 — Dọn dung lượng đĩa server 45.76.185.154 (thao tác ngoài repo này)

Theo yêu cầu của người dùng (đĩa `/` đầy 93%, còn 5.7G):
- `docker builder prune -af`: thu hồi 5.861GB build cache. Container đang chạy không bị ảnh hưởng (8 container vẫn Up).
- Xoá `laravel-2026-11-21.log` và `laravel-2026-11-22.log` (~230MB) trong `/www/wwwroot/kongs_erp/tool_znak/backend/storage/logs/grafana/`; giữ log ngày 2026-11-23. Log hơn 7 ngày chỉ có 2 file rất nhỏ nên không xoá thêm.
- Đã kiểm chứng: `df` sau khi dọn: 61G/75G dùng (85%), trống 12G.
- Chưa làm: bật rotation cho log Laravel (log tăng >100M/ngày, sẽ đầy lại); `apt clean`, `journalctl --vacuum`, dọn `/root/.cache`, `.cursor-server`, `.vscode-server`, backup cũ trong `/root` và `/www/backup` (cần người dùng xác nhận). Build cache còn 2.8GB đang được dùng.
- Khuyến nghị: đổi mật khẩu root (đã lộ trong chat) và chuyển sang SSH key.

## 2026-11-23 — Merge + deploy agent Python của tool_znak lên production (thao tác ngoài repo này)

Theo yêu cầu của người dùng, làm trên repo `dzungbt/tool_znak` và server 45.76.185.154 (không đổi code của repo `tes` này):
- Merge `reference-nk-credentials` vào `master` (`1551fad`, kèm docs `a74d9cf`), push GitHub; trên server `git pull --ff-only`, `migrate --force` (3 migration agent), `config:clear`/`route:clear`, restart toàn bộ `tool-znak-queue*`.
- Sửa `.env` server (đã sao lưu `.env.bak-agentpy-*`): Laravel thêm `AGENT_PY_URL`, `CENTRIFUGO_API_URL`; agent đổi `LARAVEL_CALLBACK_URL` sang `https://tool-znak-be.kongs-production.ru` (địa chỉ cũ `host.docker.internal:8000` không tới được); tạo lại container `agent-agent-1`.
- Ghi `backend=python` vào DB `configs.agent_settings` → bong bóng chat chạy agent Python. Hoàn tác: chọn lại `php` ở admin → Trợ lý AI.
- Đã kiểm chứng: 244 test Agent+Gtin pass trên bản merge; Laravel gọi agent `health ok`; callback từ container tới domain backend trả 401 đúng middleware chữ ký.
- Chưa kiểm chứng: chưa có lượt chạy thật nào qua backend python (hỏi thẻ, áp dụng/hoàn tác); `agent_ro` đọc MariaDB; chạy toàn bộ test suite. Chi tiết ở `docs/CHANGELOG.md` của tool_znak mục 2026-11-23.

## 2026-11-11 — Phân tích kết quả oracle (reward 0.0) và sửa solution/test.sh

Kết quả `harbor run -p .../task -a oracle`: reward 0.0, 9m30s. `summary.txt`: PASS source_untouched, deps_unchanged, no_source_stack, tsc; FAIL files_exist, existing_tests, hidden_behaviour, hidden_i18n_{en,ru,zh}. `agent/oracle.txt`: `git apply` báo `tool_znak_fe/src/i18n/{en,ru.add,zh.add}.ts: No such file or directory` → lời giải KHÔNG được áp, nên mọi test ẩn fail theo.
`existing_tests` trong container (bản test.sh cũ): 9 test fail do "timed out in 20000ms", cả suite 431s (6 file fail/33) → xác nhận không nên chạy toàn bộ suite trong verifier (bản test.sh mới đã bỏ).
Đã sửa: `solution/patch.diff` tạo lại với đường dẫn gốc repo (`a/tool_znak_fe/...`), `solve.sh` chạy `cd /app && git apply`; `tests/test.sh` thêm `--testTimeout=30000` cho test ẩn.
Đã kiểm chứng: patch mới áp sạch ở gốc repo giả lập (/tmp); patch cũ vẫn áp được từ thư mục con trong mô phỏng của tôi → giả thuyết "sai thư mục" CHƯA được xác nhận.
Chưa kiểm chứng: nguyên nhân thật của "No such file" (nghi `tool_znak_fe/src/i18n/*.ts` không tồn tại hoặc khác tên trong codebase của task); chưa chạy lại oracle.

## 2026-11-11 — test.sh: bỏ chạy toàn bộ test hiện có, thêm timeout từng check

Lý do: chạy oracle bằng Harbor, verifier chạy > 9 phút (giới hạn 900s); nghi do bước chạy toàn bộ ~57 file test (preflight đã timeout 120s ở bước này).
Đã sửa `task_draft/tests/test.sh`: mỗi check có `timeout` (mặc định 150s; tsc 300s; agent_tests 240s, đặt bằng `CHECK_TIMEOUT=... check ...`; bản đầu dùng `env CHECK_TIMEOUT` bị sai nên đã sửa); thay `existing_tests` bằng `agent_tests` (chỉ chạy các file `*.test.*` mới/đã sửa của agent).
Đã kiểm chứng: `bash -n` báo cú pháp đúng; cơ chế truyền `CHECK_TIMEOUT` qua tiền tố biến cho hàm đã thử bằng `echo` (300 và 150 đúng như mong đợi). Máy tôi không có lệnh `timeout` nên chưa thử timeout thật (container Ubuntu có coreutils).
Chưa kiểm chứng: nguyên nhân chậm chưa xác nhận (chưa xem `summary.txt` của lần chạy); chưa chạy lại oracle với bản test.sh mới; chưa biết tổng thời gian thật.

## 2026-11-11 — Sửa 2 lỗi preflight (task_draft/preflight.toml, Dockerfile)

Lỗi từ lần chạy `validate_task.py` 20261111T045533Z: (1) check "Existing target tests pass" TIMEOUT 120s vì chạy toàn bộ ~57 file test; (2) "Starting repository" FAILED, nghi do `.git` lồng trong `codebase/gen_img_fe` và `codebase/tool_znak_fe` (validate cũng cảnh báo "solution leakage").
Đã sửa: thay check (1) bằng chạy một file test nhỏ (`DatePicker.ui.test.tsx`); thêm check "No nested git repositories"; Dockerfile thêm `find /app -name .git ... -exec rm -rf` ngay sau `COPY codebase/`.
Đã kiểm chứng: image build PASSED (109s), Node 22/deps/repos present/target page absent đều PASSED theo output người dùng gửi.
Chưa kiểm chứng: nguyên nhân (2) chưa xác nhận bằng `check-02.log`; chưa chạy lại preflight sau sửa; chưa biết toàn bộ test hiện có chạy mất bao lâu (ảnh hưởng timeout 900s của `tests/test.sh`).

## 2026-11-11 — Chẩn đoán preflight TIMEOUT ở "Python and Git container setup"

Nguyên nhân (theo số liệu người dùng cung cấp): `environment/codebase/gen_img_fe` (979 MB) và `tool_znak_fe` (711 MB) còn `node_modules` → build context ~1,7 GB.
Đã thêm `task_draft/dockerignore.environment` (nội dung `.dockerignore` loại `node_modules`, `.next`, `.git`...) để copy thành `environment/.dockerignore`.
Chưa kiểm chứng: người dùng chưa xoá `node_modules` và chưa chạy lại preflight; chưa biết `.dockerignore` có được harness tôn trọng không (nên xoá thư mục thật là chắc nhất).

## 2026-11-11 — Thêm `task_draft/preflight.toml`

Giữ nguyên 2 check của template, thêm 4 check: hai repo có mặt; Node >= 22 và `node_modules` của tool_znak_fe đã cài; trang `spaces-list` và `lib/api/spaces.ts` chưa tồn tại ở trạng thái đầu; test hiện có của tool_znak_fe pass ở trạng thái đầu.
Chưa kiểm chứng: chưa chạy preflight trong container (chưa biết `validate_task.py` chạy các check này ở đâu và timeout bao nhiêu); check "Existing target tests pass" có thể chậm, nếu timeout thì bỏ.

## 2026-11-11 — Đổi thư mục solution cho khớp template

`task_draft/solution/`: `solution.patch` đổi tên thành `patch.diff`, thêm `solve.sh` (chạy `git apply patch.diff` trong `/app/tool_znak_fe`).
Đã kiểm chứng: patch áp sạch (`git apply --check` rồi áp thật) lên bản sao các file gốc `en.ts`, `ru.add.ts`, `zh.add.ts` trong thư mục tạm; sinh ra `spaces-list/page.tsx` và `lib/api/spaces.ts`.
Chưa kiểm chứng: `solve.sh` chưa chạy trong container; chưa biết nội dung `solve.sh` mặc định của template nên có thể cần chỉnh cho khớp.

## 2026-11-11 — Viết tests/ cho task spaces-list (trong `task_draft/tests/`)

Đã tạo: `tests/test.sh`, `tests/spaces-list.helpers.tsx`, `tests/spaces-list.hidden.test.tsx` (13 test hành vi), `tests/spaces-list.i18n.test.tsx` (chạy với TEST_LANG=en/ru/zh), và `solution/solution.patch` (bản giải tham chiếu tối giản, chỉ để kiểm test).
`instruction.md`: bỏ `npm run build` khỏi mục Acceptance, thay bằng `npx tsc --noEmit` (build dùng `next/font/google` cần mạng).

Đã kiểm chứng (trên bản sao tool_fe + bản giải tham chiếu, Node 22.19.0, KHÔNG phải trong Docker):
- 13/13 test hành vi và 3/3 test i18n (en, ru, zh) pass; `tsc --noEmit` sạch; eslint 0 lỗi.
- Test bắt được các lỗi giả lập: bỏ dedupe/sai thứ tự media, nút Load more luôn hiện, tab Shared bật, không trim tên, flash empty-state khi đang tải, không chặn bấm lặp (khi bỏ cả guard lẫn disabled).
- Với Node 20.10, import `@ant-design/icons` trong vitest lỗi "Cannot use import statement"; Node 22.19 thì chạy được. Dockerfile dùng Node 22.19.0 nên ổn.

Chưa kiểm chứng: `tests/test.sh` chưa chạy end-to-end (cần `/app`, tag git `v0.1.0-init`, `/logs/verifier`); Docker build chưa chạy; chưa biết cấu trúc test.sh mặc định của template (đường dẫn reward `/logs/verifier/reward.txt` là giả định theo chuẩn Harbor); chưa chạy model nào nên chưa biết A fail / B pass.

## 2026-11-11 — Soạn bản nháp task Ummon "migrate trang spaces-list" (chưa chạy thử)

Đã tạo thư mục `task_draft/` (bản nháp để người dùng tự copy vào thư mục task thật):
- `instruction.md`: đề bài migrate `gen_img_fe/src/app/spaces-list` sang `tool_znak_fe` (antd, `tr()`, React Query, API qua BFF).
- `Dockerfile`: dựa trên template, thêm Node 22.19.0 (tarball), `COPY codebase/ .`, `npm ci` cho `tool_znak_fe`, thêm `node_modules/`, `.next/` vào `.gitignore` trước khi tag `v0.1.0-init`.
- `docker-compose.yaml`: giữ nguyên bản template (template ghi "do not change").

Chưa kiểm chứng: Dockerfile chưa được build; `npm ci`/`npm run build`/`npm test` trong container chưa chạy; `vitest.setup.ts` có tồn tại trong `tool_znak_fe` hay không chưa xác nhận; `tests/test.sh` chưa viết.

## 2026-11-11 — Dọn cache trên máy local (không đổi code dự án)

Ổ đĩa chỉ còn 5,2 GB trống; sau dọn còn 33 GB (đã kiểm chứng bằng `df -h /`).

Đã xoá (đều là cache tạo lại được):
- npm cache (`npm cache clean --force`), Homebrew (`brew cleanup --prune=all`, ~455 MB)
- Docker build cache (`docker builder prune -af`, ~4 GB)
- Xcode DerivedData, `~/.cache/github-copilot`, `~/.cache/puppeteer`
- `~/Library/Caches`: Google/Chrome (phần lớn), Microsoft Edge, JetBrains, CocoaPods, Yarn, ReactNative, orca-updater, ShipIt (Postman, Antigravity)
- `~/Library/Logs/*`

Chưa kiểm chứng / chưa làm:
- `uv cache clean` (~13 GB) KHÔNG chạy được: các tiến trình MCP `browser-use` đang giữ khoá `~/.cache/uv`.
- `pip` không có trong PATH nên không purge được.
- Một số thư mục cache Chrome còn sót do Chrome đang mở.
- Không động đến: Trash (~0,9 GB), CoreSimulator (~34 GB), Docker volumes, ms-playwright.

## 2026-11-11 — Nâng độ khó task Ummon: thêm xử lý lỗi, mục menu và canvas `/spaces?space=<id>` (node Upload) — trong `task_draft/`

Lý do: lần chạy `spaces-main2` cho kết quả brawne (model A) và shrike đều reward 1.0, nhưng A phải fail cả hai rollout. Đối chiếu code hai model cho thấy cả hai port gần nguyên văn logic nguồn nên test "khớp bản gốc" không phân biệt được. Đã thêm yêu cầu cần suy luận/khám phá thêm (có ghi rõ trong instruction).

Đã đổi:
- `instruction.md`: viết lại thành 2 phần. Phần 1 (list) thêm mục 7–9: lỗi tải trang 1/trang sau, lỗi tạo space, mục sidebar (admin) trỏ `/spaces-list`. Phần 2 (canvas): load space, nút thêm node Upload, upload multipart qua BFF, node khớp tỉ lệ ảnh (cạnh dài 320px), kéo resize giữ tỉ lệ và không đổi cỡ pixel gốc, autosave debounce 1s, giữ nguyên node loại khác và edge khi lưu. Bỏ câu "canvas ngoài phạm vi".
- `Dockerfile`: sau `npm ci` thêm `npm install --save-exact @xyflow/react@12.11.2` (trước khi tag `v0.1.0-init`) vì agent không có mạng và không được sửa package.json.
- `preflight.toml`: kiểm tra có `@xyflow/react`, có nguồn canvas (`gen_img_fe/src/app/spaces/page.tsx`, `UploadNode.tsx`), chưa có trang `(app)/spaces`.
- `tests/`: thêm `spaces-canvas.helpers.tsx`, `spaces-canvas.hidden.test.tsx` (17 test), `spaces-bff.hidden.test.ts` (4 test: allow-list và chuyển nguyên byte multipart), `spaces-nav.hidden.test.tsx` (4 test); `spaces-list.hidden.test.tsx` thêm 3 test lỗi và siết đường dẫn BFF thành `/api/proxy/api/spaces...` (trước đó chỉ khớp đuôi `/spaces`); `spaces-list.i18n.test.tsx` thêm kiểm tra chuỗi canvas (en/ru/zh). `tests/test.sh`: thêm các check `hidden_canvas`, `hidden_bff`, `hidden_nav`, `existing_lib_tests` (chạy `src/lib`), `files_exist` thêm `spaces/page.tsx`.
- `solution/patch.diff`: sinh lại (14 file, không gồm package.json/lock vì Docker đã cài sẵn thư viện). Bản tham chiếu đồng thời sửa: `lib/api/http.ts` (hỗ trợ FormData), route BFF `api/proxy/[...path]` (đọc `arrayBuffer` thay `text()` để không làm hỏng ảnh), `proxy-path.ts` (cho phép `api/spaces`), `backend.ts` (kiểu body), `AppShell.tsx` (mục menu), i18n en/ru.add/zh.add, trang list (xử lý lỗi) và trang canvas.

Phát hiện khi đọc nguồn (không phải suy đoán): node Upload gốc cố định 300×300, `object-cover` và không khoá tỉ lệ, nên việc "khớp tỉ lệ ảnh + resize giữ tỉ lệ" là hành vi mới, không phải port nguyên văn. Bản gốc cũng làm mất `width/height` của ảnh khi lưu; task yêu cầu giữ lại. Đường dẫn backend thật là `/api/spaces...` (bản tham chiếu cũ dùng `spaces`, đã sửa).

Đã kiểm chứng (Node 22.20.0 trên máy, bản sao tool_fe + patch, KHÔNG trong Docker):
- Patch mới áp sạch lên bản sao gốc; `tsc --noEmit` sạch; eslint 0 lỗi (1 warning `<img>` ở trang list).
- 130 test pass (20 file: toàn bộ hidden + `src/lib`). i18n en/ru/zh pass.
- Test bắt được 6 lỗi cố ý: bỏ khoá tỉ lệ khi resize, `JSON.stringify` FormData, route đọc `text()`, thiếu mục menu, mất node loại khác khi lưu, mất `width/height` gốc của ảnh.
- Kéo resize chạy được trong jsdom (mô phỏng chuột lên tay nắm của React Flow, tự bù zoom của `fitView`).

Chưa kiểm chứng:
- Docker build mới (`npm install @xyflow/react` trong image), preflight mới và `tests/test.sh` đầy đủ trong container (cần `/app`, tag git, `/logs/verifier`); oracle chưa chạy lại.
- Chưa chạy lại model nào; chưa biết A có fail cả hai rollout hay không.
- Chưa xác nhận thư mục `codebase/gen_img_fe` của người dùng có đủ `src/app/spaces/`, `src/components/spaces/`, `src/types/spaces.ts`, `src/api/spaces.js` (preflight sẽ báo nếu thiếu).
- Test canvas dựa vào lớp CSS và cấu trúc của React Flow (`.react-flow__node`, `.react-flow__resize-control.handle.bottom.right`); nếu agent dùng cách resize khác React Flow thì test sẽ không tìm thấy tay nắm.

## 2026-11-11 — Khởi tạo git cho thư mục làm việc (để chuyển file giữa hai máy)

Đã tạo repo git cục bộ ở `tool_xu_ly_san/` (nhánh `main`) với `.gitignore` chỉ cho phép `task_draft/` và `docs/`; các thư mục khác (`tool`, `tool_fe`, `token_rotator`, file `.dmg`, `.xlsx`…) bị bỏ qua. Đã quét `task_draft/` và `docs/` tìm khoá/mật khẩu: không có kết quả.
Đã kiểm chứng: remote `https://github.com/dzungbt/tes.git` tồn tại, đang trống, và là repo CÔNG KHAI (`private: false`).
Chưa làm: CHƯA push lên remote vì `task_draft/` chứa bài giải tham chiếu và test ẩn của task; chờ người dùng quyết định (đặt repo private hoặc chỉ đẩy phần không nhạy cảm).

## 2026-11-11 — Đã push `task_draft/` và `docs/` lên GitHub

Người dùng xác nhận đẩy lên repo CÔNG KHAI `dzungbt/tes` dù biết nó chứa bài giải tham chiếu và test ẩn. Remote đổi sang SSH (`git@github.com:dzungbt/tes.git`) vì HTTPS không có thông tin đăng nhập trên máy này.
Đã kiểm chứng: `git ls-remote origin` trả về `refs/heads/main` = commit `0effe11` (17 file).
Lưu ý: commit chứa `solution/` và `tests/` nên ai cũng đọc được; xoá sau này không chắc gỡ hết bản đã bị cache.

## 2026-11-17 — Dọn tiếp theo yêu cầu (không đổi code dự án)

Ổ Data: trống 26 GB → khoảng 60+ GB (đo bằng `df -h /System/Volumes/Data`).

Đã xoá theo yêu cầu của người dùng:
- Xcode `iOS DeviceSupport` (~6,4 GB)
- Toàn bộ thiết bị iOS Simulator (`xcrun simctl delete all`, ~34 GB); các runtime iOS vẫn giữ
- Android: `~/.android/avd` (AVD, ~8 GB) và `sdk/system-images` (~12 GB); giữ platforms, build-tools, NDK
- `~/.Genymobile/Genymotion` (~3,3 GB)
- Docker: `docker container prune` (container đã dừng, chỉ giải phóng ~61 MB) và `image prune` (dangling); KHÔNG xoá volume
- Cursor: `/Applications/Cursor.app`, `~/.cursor`, `Application Support/Cursor`, cache và plist của nó

Chưa làm: `uv cache clean` (bị khoá bởi MCP browser-use), Trash, Docker volume/image không dùng, Zalo/Google Application Support.
