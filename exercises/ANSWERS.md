# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Thị Thanh Bình
Mã sinh viên: 2A202603497

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Request RAG trên Sonnet 5.5 (8,200 in + 500 out, không cache): `$0.0214`.
2. Haiku rẻ hơn trên mỗi call (`$0.0005/call` vs `$0.0100/call`), nhưng đắt hơn trên mỗi ticket resolved (`$0.6486/resolved ticket` vs `$0.1652/resolved ticket`) do tỉ lệ giải quyết thấp hơn và phải trả chi phí escalate sang người.
3. Cần tối ưu **cost per resolved ticket** (unit economics) thay vì chỉ nhìn cost per call.

## Bài 2 · Visibility & attribution

1. Các log thiếu tag bắt buộc: `req-007` (thiếu `user_id`), `req-008` (thiếu `feature`).
2. Tenant tốn nhất (prod): `acme` (`$0.1320`, chiếm `40.8%` tổng `$0.3237`). Feature tốn nhất (prod): `summary` (`$0.1290`, chiếm `39.8%`).
3. Tỉ lệ spend prod thiếu tag bắt buộc: `5.8%`. Cần ép buộc tag ở gateway để tránh chi phí không quy được trách nhiệm.

## Bài 3 · Routing & cascade theo Pareto

1. Baseline 100% Sonnet: resolution `98.3%`, `$0.00819/resolved`.
2. Ngưỡng chọn qua eval gate (`>= 90%` resolution): `0.6` (escalation `17.4%`, resolution `90.5%`, `$0.00199/resolved`), giảm ~75.7% cost/resolved so với baseline.
3. Các điểm `0.0..0.3` nằm trên Pareto frontier nhưng không qua gate vì resolution chỉ đạt `81.8% < 90%`.
4. Nếu thêm human escalation cost, ngưỡng tối ưu sẽ dịch lên cao hơn để giảm tỉ lệ ticket fail.

## Bài 4 · Prompt caching

1. Sonnet (8,000 prefix, 200 suffix, 500 output): không cache `$0.02140/req` (`$64,200/tháng`); cache hit 80% giảm còn `$0.01004/req` (`$30,120/tháng`).
2. Hit rate hoà vốn (Sonnet): `20.8%` với TTL `5m`, `51.3%` với TTL `1h`.
3. Thứ tự prefix: đặt prefix ổn định trước đạt `9 hit / 1 miss`; đặt `order ID` lên đầu chỉ đạt `2 hit / 8 miss`.
4. (tuỳ chọn) Đặt các phần ít thay đổi (system, policy, tools) lên đầu để tối đa hoá shared prefix.

## Bài 5 · Semantic-cache trap

1. Near-miss (khác mã đơn, số điện thoại, mã giảm giá) có similarity rất cao nên dễ gây false hit khi dùng semantic cache thuần tuý.
2. Tăng ngưỡng similarity giúp giảm false hit nhưng cũng làm giảm true hit trên các câu paraphrase.
3. Thêm `entity_guard` (so khớp tập entity chứa chữ số) chặn được các cặp near-miss khác entity mà vẫn giữ được paraphrase cùng entity.
4. (tuỳ chọn) Semantic cache chỉ nên bật khi có entity guard hoặc giới hạn cho các câu hỏi FAQ không phụ thuộc tham số.

## Bài 6 · Log sampling

1. Tổng `50,000` log -> giữ `8,538` log (giảm `5.9x`).
2. Số `ERROR` giữ được: `98/98` (100%).
3. Chi phí 1M log/ngày (4 KB/log): giảm từ `$2.10/ngày` xuống `$0.36/ngày`.
4. Dùng `bucket(trace_id)` giúp quyết định giữ/bỏ nhất quán cho toàn bộ log trong cùng một trace.

## Bài 7 · Cut-validation gate

1. `cut_cascade_th06.json` => `PASS` (đạt cả eval gate, latency/TTFT p95 SLO và giảm cost).
2. `cut_haiku_only.json` => `FAIL` (`eval_below_min`, `eval_regression`).
3. `cut_scale_to_zero.json` => `FAIL` (`latency_p95`, `ttft_p95` do cold start).
4. `cut_prefix_order_id_first.json` => `FAIL` (`no_savings` vì cache miss liên tục).
