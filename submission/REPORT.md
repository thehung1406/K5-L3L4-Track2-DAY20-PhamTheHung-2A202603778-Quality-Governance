# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên lô tích hợp, Q01 có 32/4.054 đơn vị lỗi và Q02 có 8/2.000, đều dẫn đến `HOLD`; Q03 có 9/4.252 và Q04 có 27/4.252, đều dẫn đến `QUARANTINE`. Q05 ghi nhận 162/4.090 khóa lặp nên `WARN`; Q06 ghi nhận 60/4.252 lần nhận ngoài giới hạn nhưng tỷ lệ đạt 98,59% vẫn vượt ngưỡng 95%, nên action của rule là `PASS`, còn `late_receipt_notice` riêng là `WARN`. Q05 và Q06 được cấu hình severity `WARN`, vì replay có thể khử lặp và một tỷ lệ nhỏ nhận muộn chưa vượt SLO; nâng action thất bại lên `HOLD` sẽ chặn thêm các lô, nhưng chỉ đổi action mà giữ ngưỡng Q06 thì lô này vẫn đạt Q06. Intake ban đầu là `HOLD`, và tổng 107 bản ghi quarantine không bằng tổng số lỗi đo được vì mỗi rule có grain riêng và pipeline cách ly theo từng giai đoạn. Gold đối soát theo `(cutoff_utc, order_date_utc, region, currency)` cùng chi tiết đơn để tránh chênh lệch giữa nhóm bù trừ trong tổng lô: ca hold có O-1042 ở Silver 240.000 VND nhưng candidate 480.000 VND, nên giữ `gold-prev`. Sau phục hồi, lô tích hợp công bố đúng một lần, gồm 1.630 đơn paid, tổng 358.429.000 VND trong 42 nhóm, theo `results/integration.json` do `python run.py all` sinh.

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn O-00141, `source_seq=2`, ở `data/integration/order_events.jsonl#L817` có số tiền nguyên không âm 261.500 VND và trạng thái `paid`, nên qua các điều kiện Q04. Ledger cùng khóa ghi 261.000 VND, chênh 500 VND, nên bản ghi `orders:0:816` bị Q01 cách ly với mã `ACCURACY_MISMATCH`, run `ecdb7c50-584e-5ea2-90b8-f0f0f1323726`. Q04 chỉ kiểm kiểu và miền giá trị; nó không chứng minh một giá trị hợp lệ là đúng với giao dịch thực. Trong hệ thật, cần nguồn thanh toán có thẩm quyền và đối soát được theo khóa, phiên bản và thời điểm, thay vì suy tính đúng từ chính bảng orders.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi minor rename là `BLOCK / BREAKING_REQUIRES_MAJOR`, major chưa được duyệt là `BLOCK / MISSING_CONSUMER_APPROVAL`, và major đủ điều kiện là `PASS / MIGRATION_VERIFIED`; hai ca bị chặn sớm có `fixture_check=SKIPPED`, ca cuối kiểm fixture đạt. Đổi tên cột được biểu diễn bằng mất cột cũ và thêm cột mới, nên candidate sau khi bỏ `status` cần major `2.0.0` thay vì `1.5.0`. Đề xuất chuyển tiếp là giữ hai cột cùng nghĩa trong 14 ngày ở bước bổ sung tương thích, xác nhận tất cả consumer đã chuyển, rồi mới loại cột cũ ở major; đây là thời gian đề xuất cần owner và consumer thống nhất, chưa phải quyết định vận hành đã được duyệt. Theo `contracts/ownership.yaml`, RACI của thay đổi là `orders_owner=A; orders_steward=R; platform_custodian=R; privacy_officer=C`, có đúng một A. Các consumer bắt buộc `revenue_dashboard`, `cancel_training_set`, `orders_agent` phải có phê duyệt đúng version và SHA-256 của candidate; workflow chạy CLI và đọc registry từ base, đọc candidate và fixture từ head. S2 không thực hiện nên không có kết luận parity với datacontract-cli.

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca deck, run ID thật của `normalize_orders` là `7924f02e-8cad-5692-bb04-7b3993fccb16`, xuất hiện trong sự kiện và `_ol_run_id` của Silver. Đường phụ thuộc kỳ vọng là `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`. Deck chỉ quan sát hai cạnh sau nên coverage `2/3`, tác động từ nguồn là `POSSIBLE_IMPACT`, còn tác động từ cột Bronze là `CONFIRMED_IMPACT`. Cần cặp `START` và `COMPLETE` hợp lệ của job ingest mang cạnh source → Bronze trong batch để xác nhận đường đầy đủ; ca full bổ sung bằng chứng này và đạt `3/3`. Run thiếu terminal thành công hoặc kết thúc `FAIL` không đóng góp cạnh, và job publish trong ca hold phát `FAIL` với output Gold rỗng.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Audit ghi `req-01` của `agent_north` được `ALLOW_REGION`, trả một hàng NORTH qua một SQL, còn `req-03` yêu cầu SOUTH bị `REGION_DENIED`, trả rỗng và thực hiện 0 SQL. Detector trên fixture công khai đạt TP=78, FP=0, FN=0, precision=recall=1 và `errors=[]`; chưa quan sát báo nhầm hoặc bỏ sót trên bộ này, nhưng kết quả không bảo đảm với tên người hoặc định dạng ngoài mẫu. Nhãn hợp đồng theo `docs/POLICY.md` và projection vẫn hạn chế cột được đọc khi detector bỏ sót; view che email, harness xử lý span trong ghi chú, PDP lấy vùng từ principal tin cậy và gateway chặn bảng gốc. [Luật 91/2025/QH15](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf), Điều 2 khoản 1, 11 và Điều 3 khoản 2–4, đặt yêu cầu về khả năng nhận diện, mục đích, lưu giữ và bảo vệ; [Nghị định 356/2025/NĐ-CP](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf), Điều 3 khoản 1, 7, liệt kê họ tên, điện thoại và số định danh, còn email và mã khách hàng liên kết cũng cần được xem xét theo khả năng nhận diện. Email che và order ID vẫn có thể liên kết nên view chưa chứng minh khử nhận dạng hoàn toàn, và hạn lưu phù hợp mục đích nằm ở Điều 3 khoản 3 của bản Công báo Luật. Theo phương án lab trong `docs/LEGAL_NOTES.md`, đề xuất quarantine tối đa 30 ngày phục vụ đối soát/phát lại và xóa sớm khi hết mục đích; đây không phải thời hạn chung do luật ấn định, cần owner/pháp chế xác nhận ngoại lệ hoặc legal hold, và core chưa tự động thực thi retention.
