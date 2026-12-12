# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Trương Văn Phong
- MSSV: 2A202604091
- Repo: https://github.com/vanphong205/K5-L3-DAY26-TruongVanPhong-2A202604091-VLMVLA-AV

Mọi kết quả dưới đây đều là **mô phỏng** trên AI20K-AV-SIM (`drive_course`, `ToyVLM` tiêm lỗi ở tỉ lệ 0,25 + lỗi hợp đồng 0,03, người lái `Expert` script, giao thông kịch bản, cảm biến rớt 3 % phát hiện, độ trễ đặt sẵn) với seed sinh từ MSSV `2A202604091` (tuning: `[121696336, 2040752867, 805883523, 685051916, 2025499204]`; eval: `[483459945, 581722209, 879382823, 1799119163, 431684448]`). Số đo được lấy trực tiếp từ `src/av/results.json` và `src/av/results/*.csv`.

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Khi giảm ngưỡng tau (từ vô cùng xuống 0,2) với guard mặc định bật trên tập tuning, số takeover/lần và tỉ lệ bước người lái sẽ tăng vì cổng độ bất định chặn thêm các đề xuất loại unsure có K mẫu bất đồng, nhưng lỗi confident (K mẫu cùng sai) sẽ không bị cổng tau phát hiện mà phải dựa vào guard. | Trên 5 seed tuning (guard mặc định bật, `latency=0.5` s, `handback=replan`): khi giảm τ từ ∞ xuống 0,2, `takeover/lần` tăng từ `6.00` lên `8.00`, `takeover_frac` tăng từ `0.32` lên `0.44`; AUROC tách lỗi `unsure` đạt `0.86` còn lỗi `confident` chỉ đạt `0.30`. | Đúng | Đúng như dự đoán: hạ τ khiến `trig_uncertainty` tăng từ `0.00` (τ=∞) lên `4.80` (τ=0.2), bắt thêm lỗi `unsure` (AUROC `0.86`) nhưng bỏ sót hoàn toàn lỗi `confident` vì cả 5 mẫu đồng thuận cùng sai (`u = 0.0`). |
| B | Khi tắt cổng độ bất định (tau = vô cùng), bổ sung kiểm tra làn (lane) và TTC (lane_ttc3 / lane_ttc4.5) sẽ giảm mạnh số vụ va chạm/5 so với không guard (none) hoặc chỉ kiểm hợp đồng (contract), đổi lại số takeover/lần tăng do guard từ chối các đề xuất đổi làn bị chiếm hoặc tiếp cận xe chậm quá gần. | Trên 5 seed tuning (τ = ∞, `latency=0.5` s): `none` đạt `2/5` đích, `3/5` va chạm, `0.00` takeover/lần; `contract` đạt `4/5` đích, `1/5` va chạm, `1.40` takeover/lần; `lane`, `lane_ttc1.5` và `lane_ttc3` đều đạt `5/5` đích, `0/5` va chạm (`5.60`–`6.00` takeover/lần); riêng `lane_ttc4.5` đạt `4/5` đích, `1/5` va chạm, `7.00` takeover/lần. | Đúng một phần | Guard kiểm tra làn (`lane`, `lane_ttc1.5`, `lane_ttc3`) đã xoá bỏ toàn bộ va chạm (`0/5` so với `3/5` của `none`), nhưng `lane_ttc4.5` lại có `1/5` va chạm và nhiều takeover hơn (`7.00` takeover/lần) do ngưỡng TTC `4.5` s quá nhạy làm cắt ngang quyền điều khiển và kích hoạt nhiều chu kỳ trả quyền sát lúc xe khác nhập làn. |
| C | Ở độ trễ cao (1 s và đặc biệt 2 s, lớn hơn ngưỡng STALE_S = 1,5 s), bật cổng tuổi quan sát sẽ làm tăng mạnh takeover_frac và số takeover/lần (thậm chí có thể gây timeout/5 hoặc chậm thời gian tới đích) vì ngay cả đề xuất vừa nhận ở độ trễ 2 s hoặc đề xuất đang chạy khi chờ chu kỳ mới ở độ trễ 1 s đã vượt quá tuổi 1,5 s nên bị guard từ chối. | Ở `latency=1.0` s (`tau=0.4`, `replan`), bật cổng tuổi làm `takeover_frac` tăng từ `0.30` lên `0.83` (tuning) và `0.33` lên `0.83` (eval), `takeover/lần` tăng từ `5.40` lên `12.80` (tuning) và `5.20` lên `14.20` (eval), eval giảm từ `5/5` xuống `3/5` đích (`1/5` va chạm, `1/5` timeout). Ở `latency=2.0` s, `takeover_frac` vọt lên `0.96` (tuning/eval) và thời gian tới đích chậm hơn (~`56.02` s tuning, `56.85` s eval), nhưng `takeover/lần` lại giảm từ `2.00`/`2.60` xuống `1.00`. | Đúng phần lớn (sai ở chiều `takeover/lần` tại 2 s) | Tại `1.0` s đúng như dự đoán do đề xuất bị quá hạn `1.5` s giữa lúc chờ chu kỳ mới nên bị từ chối lặp lại. Tuy nhiên tại `2.0` s, ngay đề xuất đầu tiên đã có tuổi `2.0 > 1.5` s nên `replan` gọi người lái cầm lái ngay từ đầu và chờ vô hạn không nhận lại quyền, dẫn tới chỉ đúng `1.00` takeover duy nhất kéo dài `96%` quãng đường. |
| E | Sau takeover ép 2 s ở lúc đường bận (sau xe cắt làn) với tau = 0,4, chế độ resume sẽ gây nhiều lần reject sau hand-back và số takeover/lần cao hơn replan vì kế hoạch cũ lưu trước takeover đã quá hạn (stale) hoặc không còn an toàn trong tình huống giao thông mới, trong khi replan đợi đề xuất mới hợp lệ mới trả quyền. | Trên 5 seed eval (`tau=0.4`, guard mặc định, ép `2.0` s): ở lúc bận, `resume` có `takeover/lần = 11.40` và `reject sau hand-back = 7.20`, cao gấp nhiều lần so với `replan` (`6.80` và `1.80`) và đối chứng `không ép` (`6.40` và `1.40`). Xu hướng tương tự ở lúc vắng (`resume` `11.80` và `7.20` so với `replan` `6.40` và `1.00`). | Đúng | Sau `2.0` s người lái giữ xe, `plan_before` khôi phục bởi `resume` có tuổi `t - t_obs >= 2.0 > STALE_S (1.5)` s (và có thể không còn phù hợp), nên bước Monitor ngay sau hand-back lập tức từ chối bằng lý do `stale` (`r_stale = 5.20` lúc bận, `5.60` lúc vắng trên eval). |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning (mỗi thiết lập 5 lượt, `latency=0.5` s, `handback=replan`, tỉ lệ lỗi 0,25). Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5 / 0, 6.00 | 5 / 0, 6.00 | 5 / 0, 7.00 | 5 / 0, 8.00 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 2 / 3, 0.00 | 4 / 1, 1.40 | 5 / 0, 5.60 | 5 / 0, 5.60 | 5 / 0, 6.00 | 4 / 1, 7.00 |

- τ được chọn: 0.6. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 6.40.
- Guard được chọn: lane. Trên 5 seed eval: tới đích 5/5, va chạm 0/5, takeover/lần 5.60.
- Ghi chú lựa chọn theo `experiments.choose` trên tuning: ở TN A (guard mặc định `lane_ttc3` + `stale` bật), cả 4 mức τ đều đạt `5/5` đích và `0/5` va chạm; `τ = 0.6` được chọn vì đồng hạng ít takeover nhất (`6.00` takeover/lần, nhỏ hơn `τ = ∞` theo tiêu chí phụ `s` nhỏ hơn, và đạt `takeover_frac = 0.32`). Ở TN B (`τ = ∞`), `lane`, `lane_ttc1.5` và `lane_ttc3` cùng đạt `5/5` đích và `0/5` va chạm, trong đó `lane` được chọn vì cùng mức takeover thấp nhất với `lane_ttc1.5` (`5.60` takeover/lần, ít hơn `6.00` của `lane_ttc3`) và tên/bộ tham số đứng trước theo thứ tự từ điển trong `choose`.
- AUROC của độ bất đồng K mẫu (`tau.info`, tính trên `438` đề xuất ở các lượt `τ = ∞` trên tuning, tỉ lệ lỗi `0.263`): chung `0.57` (`0.568`), lỗi `unsure` `0.86` (`0.860` trên `49` đề xuất), lỗi `confident` `0.30` (`0.305` trên `57` đề xuất). Giải thích vì sao cổng τ thấy loại này mà không thấy loại kia: `vote_uncertainty` chỉ đo sự bất đồng giữa `K = 5` mẫu của cùng một truy vấn. Với lỗi `unsure`, các mẫu chia rẽ nên độ bất đồng `u` cao (`u > τ` giúp cổng τ chặn được). Ngược lại, với lỗi `confident`, cả 5 mẫu cùng đồng thuận chọn một hành động sai (`u = 0.0 <= τ`) nên cổng τ bỏ sót hoàn toàn; AUROC của `confident` thậm chí dưới `0.5` (`0.30`) vì các đề xuất `ok` đôi khi có 1 mẫu nhiễu (`u = 0.2`), trong khi `confident` luôn có `u = 0.0`.
- Guard nào bắt được lỗi `confident`, và vì sao: các guard kiểm tra claims hình học và động học trên danh sách xe nhận thức `tracks` gồm `lane`, `lane_ttc1.5`, `lane_ttc3` (và `lane_ttc4.5`, tuy nhiên ngưỡng TTC `4.5` s quá bảo thủ gây 1 va chạm trên tuning). Cụ thể, `claim_reasons` kiểm tra làn đích có tồn tại (`no_lane`), làn đổi có bị xe khác chiếm trong cửa sổ `OCC_TIMES = (0, 1, 2, 3)` s với khoảng hở `< OCC_GAP = 8.0` m (`lane_occupied`), và kiểm tra `ttc < ttc_min` với xe gần nhất phía trước trên làn đích hoặc làn hiện tại (`ttc`). Nhờ đối chiếu trực tiếp với cảm biến, guard phát hiện được đề xuất sai dù cả K mẫu đều đồng thuận (`u = 0`), giảm va chạm trên tuning từ `3/5` (`none`) và `1/5` (`contract`) xuống `0/5` (`lane`, `lane_ttc1.5`, `lane_ttc3`).

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Mỗi ô (`tau=0.4`, guard mặc định bật, `handback=replan`): tới đích / va chạm / timeout (trên 5), takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 4 / 1 / 0, 7.00 | 4 / 1 / 0, 7.00 | 4 / 1 / 0, 6.80 | 4 / 1 / 0, 6.80 |
| 0,5 s | 5 / 0 / 0, 7.00 | 5 / 0 / 0, 7.00 | 5 / 0 / 0, 6.40 | 5 / 0 / 0, 6.40 |
| 1 s | 4 / 0 / 1, 5.40 | 4 / 1 / 0, 12.80 | 5 / 0 / 0, 5.20 | 3 / 1 / 1, 14.20 |
| 2 s | 4 / 1 / 0, 2.00 | 5 / 0 / 0, 1.00 | 4 / 1 / 0, 2.60 | 5 / 0 / 0, 1.00 |

- Độ trễ nào cổng tuổi bắt đầu đổi kết quả: từ `latency = 1.0` s (tại `0.25` s và `0.5` s, kết quả giữa `gate=off` và `gate=on` giống hệt nhau trên cả tuning và eval: `takeover_frac = 0.38`/`0.35` ở `0.25` s, `0.36`/`0.35` ở `0.5` s, `r_stale = 0.00`). Tại `1.0` s trên tuning, bật cổng tuổi đẩy `takeover/lần` từ `5.40` lên `12.80` (`r_stale = 12.40`), `takeover_frac` từ `0.30` lên `0.83`; trên eval `takeover/lần` tăng từ `5.20` lên `14.20` (`r_stale = 13.80`), `takeover_frac` tăng từ `0.33` lên `0.83`, và tỉ lệ tới đích giảm từ `5/5` xuống `3/5` (`1/5` va chạm, `1/5` timeout). Tại `2.0` s, bật cổng tuổi nâng tỉ lệ tới đích từ `4/5` lên `5/5` (`0/5` va chạm trên cả hai tập) nhưng người lái phải cầm lái gần như trọn lượt (`takeover_frac` tăng từ `0.24` lên `0.96` trên tuning và từ `0.26` lên `0.96` trên eval, chỉ `1.00` takeover/lần).
- Cái giá: `takeover_frac` và thời gian tới đích khi bật cổng (`tau=0.4`, `STALE_S=1.5` s): ở `1.0` s, `takeover_frac` tăng gần gấp 3 (`0.30 -> 0.83` trên tuning; `0.33 -> 0.83` trên eval) và thời gian tới đích trung bình tăng từ `49.68` s lên `56.99` s (tuning) và từ `50.75` s lên `56.83` s (eval, kèm `1/5` timeout và `1/5` va chạm). Ở `2.0` s, `takeover_frac` lên tới `0.96` (tuning `0.964`, eval `0.965`), thời gian tới đích tăng từ `49.15` s lên `56.02` s (tuning) và từ `50.05` s lên `56.85` s (eval), tức hệ 2 gần như bị vô hiệu hoá hoàn toàn (`faults_run = 0.00`).
- Cơ chế: tuổi của đề xuất được tính ở mỗi bước tại Monitor là `age = t - prop["t_obs"]`. Một đề xuất vừa nhận có `age = latency`, và trong suốt thời gian `Executor` chạy nó để chờ đề xuất kế tiếp (đến sau khoảng `max(period, latency)` giây), `age` tiếp tục tăng tới khoảng `latency + max(period, latency)`. Với `STALE_S = 1.5` s: ở `latency = 0.5` s tuổi tối đa chỉ tới `1.0` s (`<= 1.5` s) nên không bao giờ quá hạn; nhưng ở `latency = 1.0` s, đề xuất mới nhận hợp lệ lúc `age = 1.0` s, chạy được `0.5` s thì chạm ngưỡng `1.5` s trong khi đề xuất mới phải tới `1.0` s sau mới về — do đó Monitor từ chối bằng lý do `stale`, kích hoạt takeover `2.0` s rồi `replan`, lặp lại liên tục chu kỳ đổi quyền (gây `11.80` tuning / `13.20` eval `rejects_after_handback`). Ở `latency = 2.0` s, ngay lúc đề xuất đầu tiên vừa tới đã có `age = 2.0 > 1.5` s nên bị từ chối ngay lập tức, sau đó mọi chu kỳ chờ tiếp đều lại quá hạn khiến người lái giữ xe suốt phần còn lại của lượt.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval. Takeover ép 2 s (`tau=0.4`, `latency=0.5` s, guard mặc định).

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 5 / 0 / 0 | 6.40 | 1.40 |
| bận | replan | 5 / 0 / 0 | 6.80 | 1.80 |
| bận | resume | 5 / 0 / 0 | 11.40 | 7.20 |
| vắng | replan | 5 / 0 / 0 | 6.40 | 1.00 |
| vắng | resume | 5 / 0 / 0 | 11.80 | 7.20 |

- So `resume` với `replan`, có đối chứng không ép (trên 5 seed eval, `tau=0.4`, `latency=0.5` s): cả 5 điều kiện đều đạt `5/5` đích và `0/5` va chạm. Tuy nhiên, `resume` làm tăng mạnh `takeover/lần` và `reject sau hand-back`: ở lúc bận (ép ngay sau xe cắt làn), `resume` có `11.40` takeover/lần và `7.20` reject sau hand-back (`takeover_frac = 0.44`), cao hơn rõ rệt so với `replan` (`6.80` takeover/lần, `1.80` reject sau hand-back, `takeover_frac = 0.35`) và đối chứng `không ép` (`6.40` takeover/lần, `1.40` reject sau hand-back, `takeover_frac = 0.35`). Ở lúc vắng (ép tại `t = 2.0` s), `resume` vẫn lặp lại đúng hiện tượng đó với `11.80` takeover/lần và `7.20` reject sau hand-back (`takeover_frac = 0.46`) so với `replan` (`6.40` và `1.00`, `takeover_frac = 0.34`). Kết quả trên 5 seed tuning cũng hoàn toàn nhất quán (lúc bận: `resume` `11.80` tk / `6.60` reject vs `replan` `7.80` tk / `2.20` reject; lúc vắng: `resume` `11.00` tk / `6.20` reject vs `replan` `7.40` tk / `2.60` reject; `không ép`: `7.00` tk / `2.20` reject).
- Cơ chế: sau khi người lái cầm lái tối thiểu `HOLD_S = 2.0` s, `resume` trả lại đúng `plan_before` đã lưu từ trước khi takeover. Khi đó tuổi quan sát của `plan_before` ít nhất đã là `t - t_obs >= 2.0 > STALE_S (1.5)` s (chưa kể bối cảnh giao thông trước mặt trong lúc bận đã thay đổi), nên ở bước Monitor ngay sau hand-back, guard lập tức từ chối bằng lý do `stale` (`r_stale = 5.20` lúc bận, `5.60` lúc vắng trên eval), kéo người lái vào một vòng takeover mới trong vòng `AFTER_HANDBACK_S = 2.0` s và lặp lại cho đến khi một truy vấn mới về kịp. Ngược lại, `replan` gọi `vlm.restart()` và giữ người lái cho tới khi có đề xuất mới hợp lệ nên tránh được reject giả sau trả quyền. Dù vậy, ít takeover hơn không tự động đồng nghĩa an toàn hơn: khi `replan` chờ đề xuất mới hoặc nếu đánh giá trong chế độ khắc nghiệt hơn, một số đề xuất lỗi vẫn có thể lọt qua (`faults_run` trên eval ở lúc bận của `replan` là `3.20` so với `2.40` của `resume`, ở lúc vắng là `2.40` so với `1.80`; `min_gap_min` đều khoảng `1.34`–`1.50` m tương đương đối chứng `không ép`), và trong các thí nghiệm không có người giữ kịp (như `latency=1.0` s của TN C hoặc `guard=none` ở TN B), giảm takeover có thể đi kèm tăng va chạm nếu guard hoặc bộ lọc bỏ sót lỗi.
- Dữ liệu (`src/av/results/frames.csv`, trích từ seed tuning đầu tiên `121696336`, điều kiện `force=busy`, `handback=replan`, `tau=0.4`): gồm `1012` khung hình (`frame_index` `0..1011`), trong đó có `357` khung takeover (`is_takeover = 1`, chiếm `35.3%`) chia thành `7` đoạn takeover (`segment_id` `0..6`). Trong pipeline dữ liệu kiểu LeRobot, mỗi hàng đã gắn sẵn `frame_index`, `timestamp`, `authority`, `is_takeover`, `segment_id` và `action = [steer, accel]`: ta có thể dùng `is_takeover` và `segment_id` để lọc hoặc tăng trọng số cho các đoạn can thiệp chất lượng cao của người lái (theo kiểu HG-DAgger) khi huấn luyện/fine-tune policy, hoặc dùng biên chuyển từ `policy` sang `human` để đánh dấu điểm lỗi cần học sửa. Một rủi ro lớn khi học trực tiếp từ các đoạn takeover là **lệch phân phối (distribution / covariate shift)** và **nhiễu nhân quả**: phần lớn khung `is_takeover = 1` rơi vào các trạng thái khẩn cấp hoặc đang sửa sai sau khi policy cũ đã đưa xe vào thế nguy hiểm, nên nếu huấn luyện thuần trên các đoạn này hoặc dùng máy móc dữ liệu quanh biên chuyển quyền, policy học được có thể phản ứng giật cục, quá bảo thủ hoặc bắt chước hành động giữ làn/phanh muộn trong trạng thái bình thường.

## 4. Giới hạn

Tất cả thí nghiệm trong báo cáo là **mô phỏng** trên AI20K-AV-SIM và không suy thẳng ra xe thật hay mô hình VLM thật. Cụ thể 4 thành phần thay thế ảnh hưởng trực tiếp tới kết luận:

1. Hệ 2 (`ToyVLM` tiêm lỗi): `ToyVLM` thực chất đọc trạng thái thật qua `Oracle` rồi tiêm lỗi nhân tạo (`FAULT_RATE = 0.25` theo chuỗi hình học `BURST = 3.0`, chia đều `unsure` / `confident`, cộng `0.03` lỗi `contract`). Hệ quả: tỉ lệ AUROC của `vote_uncertainty` (`0.86` cho `unsure`, `0.30` cho `confident`) phản ánh đúng quy luật tiêm mẫu nhân tạo trong `ToyVLM`, còn một VLM/VLA thật nhìn ảnh RGB có thể mang các dạng ảo giác khác hoặc tương quan phức tạp hơn giữa độ bất định token và sai số điều khiển.
2. Người lái (`Expert` script): người lái trong bài là thuật toán ACC + kiểm tra khoảng trống `lane_is_safe` không có trễ phản xạ, không mệt mỏi và đọc trực tiếp `tracks`. Hệ quả: mọi lượt takeover trong mô phỏng đều can thiệp tức thời sau đúng 1 bước (`0.05` s) và an toàn hơn thực tế rất nhiều; với người lái thật cần thời gian nhận thức/cầm vô-lăng (`1`–`2` s), mức `HOLD_S = 2.0` s hoặc số lần chuyển quyền dày như ở `latency=1.0` s sẽ gây quá tải và nguy hiểm hơn số liệu ở đây.
3. Cảm biến và giao thông kịch bản: đầu vào nhận thức là danh sách vật thể Frenet có nhiễu Gauss và rớt phát hiện `3 %`, trong khi các xe khác trên cao tốc chạy theo kịch bản cố định và **không phản ứng** (không nhường hay phanh tránh xe mình). Hệ quả: không có pipeline camera/LiDAR thật với lỗi nhận diện phân loại hay che khuất vật lý phức tạp, đồng thời việc xe xung quanh không biết nhường khiến các tình huống kẹt làn hoặc đổi làn bị đẩy vào kịch bản khắc nghiệt theo một chiều khác với giao thông thật.
4. Độ trễ đặt sẵn: `latency` là một hằng số cố định (`0.25`–`2.0` s) mỗi lượt thay vì phân phối trễ động có đuôi dài (tail latency) trên phần cứng thật. Hệ quả: điểm gãy sắc nét của cổng `STALE_S = 1.5` s tại `latency = 1.0` s là đặc trưng cho thiết lập cố định này; ngoài thực tế khi độ trễ dao động ngẫu nhiên quanh ngưỡng, hiện tượng quá hạn sẽ xảy ra ngắt quãng và cần ngưỡng mềm hoặc thích nghi theo bối cảnh.

## 5. Bonus

- Giảm tốc thay cho takeover (`guard --fallback`, trên 5 seed tuning, `τ = ∞`, `latency = 0.5` s):

| Guard | Không fallback: đích / va chạm / timeout, tk/lần | Có fallback: đích / va chạm / timeout, tk/lần, fallback/lần |
|---|---|---|
| `none` | 2 / 3 / 0, 0.00 | 2 / 3 / 0, 0.00, 0.00 |
| `contract` | 4 / 1 / 0, 1.40 | 4 / 1 / 0, 0.00, 1.40 |
| `lane` | 5 / 0 / 0, 5.60 | 4 / 1 / 0, 0.00, 14.00 |
| `lane_ttc1.5` | 5 / 0 / 0, 5.60 | 4 / 1 / 0, 0.00, 14.40 |
| `lane_ttc3` | 5 / 0 / 0, 6.00 | 3 / 2 / 0, 0.00, 13.80 |
| `lane_ttc4.5` | 4 / 1 / 0, 7.00 | 4 / 0 / 1, 0.00, 23.80 |

Nhận xét B+: `fallback_plan` loại bỏ hoàn toàn số lần gọi người lái (`takeover/lần = 0.00` ở mọi guard), thay bằng `13.80`–`23.80` lần kích hoạt `SLOW` tại chỗ ở các guard kiểm làn. Tuy nhiên, giảm tốc tại chỗ trong làn không thay thế được người lái khi làn hiện tại đã bị chặn hoặc xe đang đổi dở làn (vì `Executor` với `SLOW` chỉ bám làn hiện tại ở tốc độ tối đa `15` m/s mà không tự chuyển làn né xe tải đứng yên hay xe cắt làn), khiến `lane`, `lane_ttc1.5` bị `1/5` va chạm, `lane_ttc3` bị `2/5` va chạm (tăng từ `0/5`), còn `lane_ttc4.5` tránh được va chạm (`0/5`) nhưng trả giá bằng `1/5` timeout và `23.80` lần fallback.

- D · cửa sổ nhãn (`window`, trên 5 seed tuning, `τ = 0.4`, `latency = 0.5` s, `handback = replan`):
  - `W = 0.5 s`: precision `0.29`, recall `0.26`
  - `W = 1.0 s`: precision `0.20`, recall `0.36`
  - `W = 2.0 s`: precision `0.11`, recall `0.40`
  - `W = 3.0 s`: precision `0.08`, recall `0.43`
  - Nhận xét: khi mở rộng cửa sổ `W` từ `0.5` s lên `3.0` s, `recall` tăng chậm (`0.26 -> 0.43`) nhưng `precision` tụt mạnh từ `0.29` xuống chỉ còn `0.08`. Dùng nhãn "W giây trước takeover" làm nhãn lỗi cho dữ liệu sửa lỗi là **nhãn rất nhiễu**, vì: (1) nhiều takeover nổ ra ngay tại bước nhận đề xuất mới bị cổng τ hoặc guard chặn trước khi đề xuất đó kịp chạy (`fault_frames` bằng 0 trước takeover, nên các khung `W` giây trước đó thực chất đang chạy một kế hoạch hợp lệ -> false positive làm giảm precision); (2) ngược lại, một đề xuất lỗi nhưng chưa kích hoạt guard ngay hoặc bị người lái chờ hết `HOLD_S` có thể kéo dài lâu hơn `W` giây nên không nằm trong cửa sổ trước takeover (giảm recall).

- F · jerk (`jerk`, trên 5 seed tuning, `τ = 0.4`, `latency = 0.5` s, `handback = replan`, tổng cộng `n_switch = 69` lần đổi quyền ở cả hai cấu hình):
  - Không làm mượt (`blend_s = 0.0 s`): jerk đỉnh quanh lúc đổi quyền `133.55` m/s³, phần còn lại `10.65` m/s³, va chạm `0/5`.
  - Có `blend_switch` (`blend_s = 0.5 s`): jerk đỉnh quanh lúc đổi quyền giảm hơn 8 lần xuống `16.35` m/s³, phần còn lại `11.05` m/s³, vẫn đạt `0/5` va chạm.
  - Nhận xét: pha trộn tuyến tính điều khiển trong `0.5` s (`10` bước) tại thời điểm chuyển quyền giúp triệt tiêu cú nhảy bước về góc lái và gia tốc giữa `Executor` và `Expert` (từ `133.55` xuống `16.35` m/s³, gần với mức bình thường `11.05` m/s³) mà không làm phát sinh va chạm trên tập tuning.

## Ghi nhận hỗ trợ

Sử dụng trợ lý AI để hỗ trợ triển khai mã nguồn các hàm TODO/Bonus trong `src/av/av_lab/solution.py`, chạy chuỗi thí nghiệm theo kịch bản `run_all.py`, kiểm tra tái lập bằng `verify.py --rerun` và biên tập bản nháp báo cáo; đã tự kiểm tra toàn bộ logic quyết định (chỉ dùng cảm biến, không đọc `_fault` hay dữ liệu ẩn) và đối chiếu từng con số với `src/av/results.json` và `src/av/results/*.csv`.
