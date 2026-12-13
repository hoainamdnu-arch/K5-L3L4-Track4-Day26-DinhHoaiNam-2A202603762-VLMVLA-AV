# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Đinh Hoài Nam
- MSSV: 2A202603762
- Repo: https://github.com/hoainamdnu-arch/K5-L3L4-Track4-Day26-DinhHoaiNam-2A202603762-VLMVLA-AV
- Ngày thực hiện: 13/12/2026 (UTC+7).

Mọi kết quả dưới đây là **mô phỏng** trên AI20K-AV-SIM: ToyVLM tiêm lỗi, người lái là expert script, cảm biến là danh sách vật thể nhiễu và giao thông chạy theo kịch bản. Đây là runtime giám sát một policy đồ chơi, không huấn luyện hay đánh giá VLM/VLA thật.

Nguồn số liệu: [results.json](../../src/av/results.json), các bảng [results/](../../src/av/results/) và mã [solution.py](../../src/av/av_lab/solution.py). Chỉ sửa các khối TODO và bonus trong `solution.py`; giữ nguyên test, simulator, lưới quét, `choose`, runner và bộ kiểm. Bản mã sinh kết quả có `solution_sha = fbcc770df298`.

## Thiết lập và cách triển khai

Tuning: `683522037, 440630343, 974787387, 1960572093, 2060010199`. Eval: `249078120, 2069790680, 2004801485, 495791189, 740326559`. Hai tập sinh từ MSSV bằng runner có sẵn. Mỗi điều kiện có 5 seed; không gộp tuning và eval để chọn cấu hình.

Mặc định: bước 0,05 s (20 Hz), K = 5, latency 0,5 s, `HOLD_S = 2 s`, `STALE_S = 1,5 s`, `TTC_MIN = 3 s`, `handback = replan`. TN A quét τ với guard mặc định; TN B tắt cổng τ và tắt kiểm tuổi theo thiết kế đề; TN C/E/D/F dùng cố định τ = 0,4 theo runner, không thay bằng τ thắng ở A. Tỉ lệ lỗi cấu hình là 0,25; không đồng nhất tham số này với tỉ lệ đề xuất thực sự sai được đo từ log.

Các quyết định chỉ dùng quan sát và danh sách xe nhận thức được. `_fault` và `_kind` chỉ được chép vào log để bộ chấm tính AUROC và lỗi đã chạy. Vòng kín không dùng xe thật, Oracle, `score_drive` hay bộ sinh ngẫu nhiên toàn cục.

- Hợp đồng kiểm kiểu và miền giá trị; loại bool khỏi thời gian và chỉ số làn, loại NaN/inf và mẫu rỗng. Đề xuất hỏng chỉ có lý do `contract` trong guard.
- Độ bất định `u = 1 - max_count/K`; mẫu rỗng trả 1. TTC bằng 0 khi đã hết khoảng cách, vô cùng khi không đuổi kịp, còn lại bằng khoảng cách cản chia tốc độ đóng.
- Guard đổi làn kiểm khoảng cách cản dự báo ở 0/1/2/3 s; TTC xét xe gần nhất phía trước thuộc làn đích hoặc làn xe đang chiếm. `SLOW` được miễn kiểm TTC theo đặc tả. Không có làn đích thì trả riêng `no_lane`.
- Mỗi bước đọc tracks một lần, gọi planner, xử lý takeover ép, xét đề xuất mới, kiểm lại kế hoạch đang chạy, xử lý hết hold rồi mới điều khiển. Đề xuất đến trong hold bị bỏ. Takeover do đề xuất mới lưu kế hoạch cũ; takeover do monitor loại bỏ chính kế hoạch đang nguy hiểm.
- `resume` tiếp tục kế hoạch trước takeover. `replan` huỷ yêu cầu đang chờ và gọi lại planner; người lái giữ quyền tới khi nhận đề xuất vượt qua cả cổng τ lẫn guard. Chỉ tính hand-back thành công khi quyền thực sự được trả. Reject trong 2 s sau trả quyền được đếm riêng; takeover ép không tính là reject.
- Mỗi bước simulator có đúng một control và nhãn `policy/human/fallback`. Đoạn human dùng đầu mút phải không tính; frames có thời gian, mã đoạn và action. Jerk chỉ dùng phần mẫu trùng độ dài authority, với cửa sổ ±0,5 s quanh lần đổi quyền.

## 0. Dự đoán so với kết quả

Dự đoán được chép nguyên văn từ `results.json`, ghi bằng `predict` trước lần chạy đầu tiên; nhật ký thứ tự nằm trong `results/runs.csv`.

| TN | Dự đoán | Kết quả đo | Đúng / sai và giải thích |
|---|---|---|---|
| A | Với guard mặc định, latency 0,5 s và replan, hạ tau từ vô cùng xuống 0,2 sẽ tăng takeover/lần do chặn thêm mẫu bất đồng; AUROC của lỗi unsure sẽ cao hơn confident vì các mẫu confident cùng sai vẫn cho u bằng 0. Không kỳ vọng va chạm giảm đơn điệu. | Tuning: τ ∞ → 0,2 tăng takeover/lần 6,6 → 9,4; cả hai 0/5 va chạm. AUROC unsure 0,8399, confident 0,3052. | Đúng về tải người lái và phân biệt loại lỗi. Guard đã tránh va chạm ở toàn bộ lưới tuning nên thêm cổng τ không tăng số lượt an toàn trong tập này. |
| B | Khi tau tắt, guard kiểm làn và TTC sẽ giảm va chạm/5 so với chỉ kiểm hợp đồng do phát hiện đổi làn vào xe và đuổi xe trước. Tăng TTC từ 1,5 lên 4,5 s có thể tăng takeover/lần và takeover_frac vì từ chối sớm hơn, nhưng không bảo đảm tới đích nhiều hơn. | Tuning: contract 0/5 va chạm; lane_ttc1.5/3/4.5 lần lượt 0/0/1 va chạm. Tăng TTC 1,5 → 4,5 s làm takeover/lần 6,0 → 5,2, takeover_frac 0,2879 → 0,2808. | Không được dữ liệu xác nhận. TTC cao thay đổi thời điểm đổi quyền và quỹ đạo; một lượt kết thúc sớm do va chạm cũng giảm cơ hội phát sinh takeover. Không có quan hệ đơn điệu theo ngưỡng. |
| C | Với tau 0,4 và guard mặc định, bật cổng tuổi 1,5 s sẽ tăng takeover_frac rõ ở latency 1 và 2 s vì kế hoạch đang chạy tiếp tục già đi khi chờ đề xuất sau; có thể giảm va chạm/5 nhưng tăng thời gian người lái. Latency 0,25 và 0,5 s dự kiến ít khác biệt. | Eval: latency 1 s tăng takeover_frac 0,3033 → 0,8399, vẫn 1/5 va chạm. Latency 2 s tăng 0,3175 → 0,9648 và giảm va chạm 1/5 → 0/5. Hai độ trễ nhỏ cho kết quả giống nhau khi tắt/bật. | Đúng về cơ chế và chi phí. Lợi ích va chạm chỉ xuất hiện ở 2 s trên tập eval này; 1 s chưa cải thiện kết cục. |
| E | Với tau 0,4, guard mặc định và latency 0,5 s, sau takeover ép 2 s lúc bận, resume có thể có nhiều reject sau hand-back và takeover/lần hơn replan vì tiếp tục kế hoạch cũ. Lúc vắng chênh lệch có thể nhỏ hơn; vẫn phải so va chạm/5 với đối chứng không ép. | Eval bận: resume/replan có takeover/lần 10,6/8,4 và reject 6,2/2,2. Eval vắng: 10,8/7,6 và 7,2/3,6. | Đúng hướng về takeover và reject; chênh takeover lúc vắng 3,2 lại lớn hơn lúc bận 2,2. Replan không thắng theo mọi metric: lúc vắng có 1/5 va chạm, resume 0/5. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning. Mỗi ô: **tới đích / va chạm trên 5 lượt; takeover/lần**. Các điều kiện khác giữ như phần thiết lập.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5 / 0; 6,6 | 5 / 0; 6,6 | 5 / 0; 7,4 | 5 / 0; 9,4 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 5 / 0; 0,0 | 5 / 0; 1,4 | 4 / 1; 5,4 | 5 / 0; 6,0 | 5 / 0; 6,6 | 4 / 1; 5,2 |

- τ được chọn: **0,6**. Trên 5 seed eval, guard mặc định, latency 0,5 s, replan: tới đích **4/5**, va chạm **0/5**, timeout **1/5**, takeover/lần **7,0**, takeover_frac **0,3036**.
- Guard được chọn: **none**. Trên 5 seed eval, τ = ∞, latency 0,5 s, replan: tới đích **3/5**, va chạm **2/5**, timeout **0/5**, takeover/lần **0,0**, takeover_frac **0,0000**.

Quy tắc `choose` ưu tiên tỷ lệ tới đích, rồi ít va chạm, rồi ít takeover, cuối cùng tuple cấu hình nhỏ nhất. Trong A, τ = 0,6 và ∞ hoà ba tiêu chí đầu trên tuning, nên chọn 0,6. Trong B, `none` đạt 5/5, không va chạm và không takeover trên tuning nên thắng. Eval của B cho thấy lựa chọn trên chỉ 5 seed chưa bảo đảm khái quát: 2/5 va chạm dù tuning là 0/5. Không chọn lại guard sau khi đọc eval; cũng không có số eval của các guard B chưa được chọn để khẳng định chúng thắng trên eval.

Với 5 mẫu thuộc 4 action, nhóm đông nhất có ít nhất 2 mẫu nên u hợp lệ tối đa là 0,6. Cổng dùng điều kiện nghiêm ngặt `u > tau`, vì vậy τ = 0,6 không chặn đề xuất 5 mẫu hợp lệ. Mẫu rỗng có u = 1 vẫn bị cổng này chặn trước guard. Trên tuning A, τ = 0,6 và ∞ có cùng takeover/lần 6,6 và cùng 6,0 đề xuất lỗi đã chạy/lượt; khác ở phân loại trigger: uncertainty trung bình 0,4 so với 0,0, còn guard 6,2 so với 6,6. Không diễn giải việc τ = 0,6 được chọn thành bằng chứng nó đã lọc hiệu quả lỗi unsure.

AUROC (`tau.info`, từ các lượt τ = ∞ trên tuning, guard mặc định): chung **0,5943**, lỗi `unsure` **0,8399** (41 đề xuất), lỗi `confident` **0,3052** (37 đề xuất). Có 454 đề xuất và tỷ lệ thực sự sai **0,2026**. Lỗi unsure thường có nhiều ý kiến khác nhau nên u cao; lỗi confident cho cùng một hành động sai nên u = 0, giống nhiều đề xuất đúng. AUROC confident còn dưới 0,5 vì đề xuất đúng vẫn có thể có chút bất đồng trong khi confident luôn đồng thuận. u đo bất đồng, không phải xác suất an toàn.

Các guard có kiểm làn bắt được lỗi confident khi làn đích không tồn tại hoặc bị chiếm; các guard thêm TTC còn bắt được việc đuổi sát xe trước dù K mẫu đồng thuận. Chỉ kiểm hợp đồng không bắt được một đề xuất sai nhưng đúng định dạng. Đây là khả năng theo điều kiện guard, không phải tuyên bố bắt mọi lỗi confident. Ví dụ trên tuning B với τ tắt, `lane_ttc3` cho trung bình **6,0 đề xuất lỗi đã chạy/lượt**, so với **15,0** khi `none`; chỉ số này gộp mọi loại lỗi, không phải riêng confident.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

τ = 0,4, replan, guard hợp đồng + làn + TTC 3 s. `off` chỉ tắt kiểm tuổi, `on` dùng ngưỡng 1,5 s. Mỗi ô: **tới đích / va chạm / timeout trên 5 lượt; takeover/lần**.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5 / 0 / 0; 8,2 | 5 / 0 / 0; 8,2 | 5 / 0 / 0; 8,0 | 5 / 0 / 0; 8,0 |
| 0,5 s | 5 / 0 / 0; 7,4 | 5 / 0 / 0; 7,4 | 4 / 0 / 1; 7,0 | 4 / 0 / 1; 7,0 |
| 1 s | 5 / 0 / 0; 4,8 | 5 / 0 / 0; 16,2 | 4 / 1 / 0; 4,2 | 4 / 1 / 0; 14,0 |
| 2 s | 5 / 0 / 0; 2,6 | 5 / 0 / 0; 14,0 | 4 / 1 / 0; 4,0 | 5 / 0 / 0; 14,0 |

Chi phí tải người lái và thời gian hoàn thành:

| Split | Latency | takeover_frac tắt → bật | Thời gian tới đích trung bình tắt → bật (s) |
|---|---|---|---|
| tuning | 0,25 s | 0,3580 → 0,3580 | 50,15 → 50,15 |
| tuning | 0,5 s | 0,3521 → 0,3521 | 50,50 → 50,50 |
| tuning | 1 s | 0,2856 → 0,8346 | 49,35 → 57,33 |
| tuning | 2 s | 0,2083 → 0,9649 | 48,88 → 56,90 |
| eval | 0,25 s | 0,3591 → 0,3591 | 49,17 → 49,17 |
| eval | 0,5 s | 0,3178 → 0,3178 | 48,56 → 48,56 |
| eval | 1 s | 0,3033 → 0,8399 | 49,63 → 57,25 |
| eval | 2 s | 0,3175 → 0,9648 | 54,29 → 56,84 |

`takeover_frac_mean` là trung bình tỷ lệ bước human của từng lượt, không phải tỷ lệ gộp tất cả các bước. `time_to_complete_mean` chỉ tính lượt tới đích, bỏ giá trị null của lượt thất bại; ở latency 2 s trên eval, hai trung bình thời gian vì vậy dựa trên 4 và 5 lượt khác nhau.

Cổng bắt đầu đổi **hành vi giám sát ở latency 1 s**: tuning takeover/lần 4,8 → 16,2, eval 4,2 → 14,0. Dù đề xuất mới về chỉ có tuổi khoảng 1 s, planner chỉ giữ một yêu cầu đang bay; lúc chờ đề xuất kế tiếp, tuổi của kế hoạch đang chạy tăng vượt 1,5 s. Monitor mỗi bước bắt được việc này. Trên eval 1 s, số lý do stale trung bình tăng từ 0 lên **12,0/lượt**, nhưng cả hai cổng vẫn có 1/5 va chạm.

Ở latency 2 s, đề xuất đã cũ ngay lúc về; nếu u không chặn trước thì guard sẽ từ chối stale, kể cả sau replan. Trên eval, stale trung bình **13,2/lượt**, người lái chiếm **96,48%** số bước. Đây là mức trễ đầu tiên trong lưới làm thay đổi kết cục tới đích/va chạm khi bật cổng: 4/5 và 1/5 thành 5/5 và 0/5. Kết quả đạt được chủ yếu nhờ expert lái; không thể kết luận hệ tự hành hoạt động tốt ở độ trễ 2 s.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval, τ = 0,4, guard mặc định có kiểm tuổi 1,5 s và TTC 3 s, latency 0,5 s. Takeover ép 2 s bắt đầu ở bước đủ điều kiện đầu tiên từ `t_cut + 0,5 s` (bận), hoặc từ 2 s (vắng); nếu đang human thì chờ đến lúc policy lái. `none` là đối chứng không ép.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back | takeover_frac |
|---|---|---|---|---|---|
| không ép | replan | 4 / 0 / 1 | 7,0 | 2,6 | 0,3178 |
| bận | replan | 4 / 0 / 1 | 8,4 | 2,2 | 0,3699 |
| bận | resume | 5 / 0 / 0 | 10,6 | 6,2 | 0,4091 |
| vắng | replan | 3 / 1 / 1 | 7,6 | 3,6 | 0,4109 |
| vắng | resume | 5 / 0 / 0 | 10,8 | 7,2 | 0,4244 |

Các cột kết cục là số lượt trên 5; takeover và reject là trung bình sự kiện/lượt. Takeover ép được đếm vào takeover nhưng không vào reject sau hand-back.

Với các điều kiện eval trên, lúc bận, replan giảm takeover/lần **10,6 → 8,4** và reject **6,2 → 2,2** so với resume; cả hai không va chạm, nhưng resume tới đích 5/5 còn replan 4/5 vì một timeout. Đối chứng replan không ép cũng 4/5 và 0 va chạm, nên ép bận với replan tăng tải người lái mà không cải thiện số lượt tới đích trên tập này.

Lúc vắng trên eval, replan giảm takeover/lần **10,8 → 7,6**, reject **7,2 → 3,6** so với resume, nhưng có **1/5 va chạm** và chỉ tới đích 3/5; resume tới đích 5/5, không va chạm. So với đối chứng không ép, replan vắng thêm một va chạm. Vì vậy không đánh giá hand-back chỉ bằng số takeover. Tuning cũng không thay thế được eval: lúc bận, tuning lại cho replan 5/5 tới đích và resume 4/5.

Cơ chế lặp: resume có thể tiếp tục kế hoạch dựa trên quan sát trước khoảng hold 2 s; tuổi vượt ngưỡng stale hoặc bối cảnh làn đã đổi khiến monitor từ chối lại ngay sau trả quyền. Trên eval, lý do stale trung bình của resume là **4,8/lượt lúc bận**, **5,0/lượt lúc vắng**, so với 0 của replan ở cả hai điều kiện. Replan đợi đề xuất mới để tránh cơ chế này, nhưng đổi thời điểm điều khiển và quỹ đạo tương tác với xe chạy kịch bản; các số tổng hợp chưa đủ quy nguyên nhân riêng lẻ của va chạm cho một hành động cụ thể. K mẫu đồng thuận, cảm biến nhiễu và expert script cũng không bảo đảm tránh hết nguy hiểm.

`frames.csv` là lượt **tuning seed 683522037, busy + replan**, không phải toàn bộ 50 lượt E: **1.036 khung**, **418 khung human**, **9 đoạn takeover**, tỷ lệ human **418/1036 = 0,4035**, tương ứng **20,90 s** điều khiển. Mỗi dòng gồm `frame_index`, `timestamp`, `authority`, `is_takeover`, `segment_id`, `steer`, `accel`. Mỗi bước có một dòng; đoạn được cắt `[start, end)` để không trùng khung.

Trong dữ liệu kiểu LeRobot có thể dùng `is_takeover` để lấy action của expert, `segment_id` để cắt episode con, timestamp để ghép quan sát và authority để phân biệt nguồn hành động. Đây mới là bản xuất nhãn/action theo tinh thần LeRobot, chưa phải dataset LeRobot đầy đủ có ảnh và metadata. Rủi ro khi học là nhãn human không đồng nghĩa hành động tối ưu: expert có sai sót, các đoạn bị thiên lệch vào tình huống khó, và các khung trước takeover có thể vẫn an toàn. Số sự kiện takeover có thể khác số đoạn human nếu đề xuất tiếp tục bị từ chối trong giai đoạn chờ replan.

## 4. Giới hạn

1. **ToyVLM tiêm lỗi:** hệ 2 đọc giao thông thật rồi tiêm các nhóm lỗi, không suy luận từ ảnh/ngôn ngữ. AUROC unsure/confident phản ánh cơ chế sinh mẫu này; không suy ra độ tin cậy của một VLM thật hay coi u là xác suất va chạm.
2. **Người lái expert script:** ACC và kiểm khoảng trống chạy ngay ở 20 Hz, không có phản xạ và mệt mỏi của người thật. Mức human 96,48% ở C eval latency 2 s không chứng minh một người thật có thể duy trì chất lượng can thiệp đó.
3. **Cảm biến và giao thông kịch bản:** danh sách xe có nhiễu và rớt phát hiện 3%, không phải pipeline camera/LiDAR; xe khác không phản ứng với xe mình. Guard có thể bỏ sót nguy hiểm không có trong nhận thức, và một can thiệp sớm hơn có thể đưa xe tới điểm giao cắt ở thời điểm khác. Vì vậy tăng TTC hoặc giảm takeover không bảo đảm va chạm giảm đơn điệu như tuning B và eval E đã cho thấy.
4. **Độ trễ đặt sẵn:** mỗi lượt dùng latency cố định, không đo trên phần cứng và không mô hình hoá đầy đủ jitter/mất gói. Mốc đổi hành vi 1 s và đổi kết cục 2 s chỉ thuộc lưới đang thử cùng ngưỡng stale 1,5 s, không phải ngưỡng triển khai cho xe thật.

Ngoài ra, mỗi điều kiện chỉ có 5 seed, một lượt đã tương ứng 20 điểm phần trăm. Không có khoảng tin cậy hay chứng minh an toàn; lựa chọn `none` ở B minh hoạ giới hạn cỡ mẫu tuning.

## 5. Bonus

### Giảm tốc thay cho takeover (B+)

Seed tuning, τ = ∞, latency 0,5 s, các guard B không kiểm tuổi. Mỗi dòng so cùng guard với takeover thông thường và với fallback `SLOW` trong làn hiện tại. Các bộ ba là **tới đích / va chạm / timeout trên 5**.

| Guard | Takeover: kết cục | Takeover/lần | Fallback: kết cục | Takeover/lần khi fallback | Fallback/lần |
|---|---|---|---|---|---|
| none | 5 / 0 / 0 | 0,0 | 5 / 0 / 0 | 0,0 | 0,0 |
| contract | 5 / 0 / 0 | 1,4 | 5 / 0 / 0 | 0,0 | 1,8 |
| lane | 4 / 1 / 0 | 5,4 | 5 / 0 / 0 | 0,0 | 9,4 |
| lane_ttc1.5 | 5 / 0 / 0 | 6,0 | 4 / 1 / 0 | 0,0 | 10,4 |
| lane_ttc3 | 5 / 0 / 0 | 6,6 | 4 / 0 / 1 | 0,0 | 18,0 |
| lane_ttc4.5 | 4 / 1 / 0 | 5,2 | 3 / 1 / 1 | 0,0 | 16,6 |

Ở B+ tuning, fallback loại hết takeover vì τ tắt và guard chuyển sang executor SLOW. Tuy nhiên cùng `lane_ttc3`, fallback đổi từ 5/5 tới đích thành 4/5 và thêm timeout; cùng `lane_ttc1.5`, fallback thêm một va chạm. Giảm tốc trong làn không thay thế mọi thao tác tránh nguy hiểm của expert. Kết quả lane cải thiện từ 1 va chạm xuống 0 trên tuning cũng không chứng minh fallback tốt hơn nói chung. `none` không gọi guard nên không phát sinh fallback. Không có lượt eval B+ trong thiết kế này.

### D · Cửa sổ nhãn trước takeover

Seed tuning, τ = 0,4, guard mặc định, latency 0,5 s, replan. Precision/recall là trung bình theo seed của nhãn W giây trước takeover so với khung đang chạy đề xuất lỗi; runner bỏ giá trị null khi không có mẫu ở mẫu số, nên không phải tỷ lệ gộp tất cả các khung.

| W (s) | Precision | Recall |
|---|---|---|
| 0,5 | 0,1483 | 0,4242 |
| 1,0 | 0,0944 | 0,5212 |
| 2,0 | 0,0546 | 0,5758 |
| 3,0 | 0,0510 | 0,7333 |

Trong điều kiện D tuning này, tăng W từ 0,5 lên 3 s tăng recall 0,4242 → 0,7333 nhưng giảm precision 0,1483 → 0,0510. Takeover còn do guard và độ bất định, không nhất thiết do đề xuất lỗi đã được thực thi; cửa sổ dài kéo thêm khung policy đúng hoặc khung human trước đó vào nhãn. Vì vậy dùng mọi khung trước takeover như nhãn lỗi sẽ tạo nhiều dương tính giả. Đây là nhãn hỗ trợ lấy mẫu để rà soát, không phải ground truth sửa lỗi.

### F · Jerk lúc đổi quyền

Seed tuning, τ = 0,4, guard mặc định, latency 0,5 s, replan; vùng gần switch là ±0,5 s. Hai cột jerk là **trung bình của cực đại mỗi lượt**, đơn vị m/s³; `n_switch` là tổng 5 lượt.

| Blend (s) | Jerk gần đổi quyền | Jerk phần còn lại | n_switch | Va chạm/5 |
|---|---|---|---|---|
| 0 | 135,1405 | 11,6275 | 59 | 0 |
| 0,5 | 16,3909 | 11,6556 | 59 | 0 |

Trong F tuning, blend 0,5 s giảm jerk gần đổi quyền khoảng **87,87%**, giữ tổng số switch 59; jerk ở phần còn lại gần như không đổi. Điều khiển được nội suy từ control thực gửi trước switch tới control mới với a = k/n; lần đổi quyền tiếp theo khởi động lại cửa sổ blend. Không suy ra an toàn hoặc thoải mái của người ngồi xe thật từ chỉ số mô phỏng này; làm mượt còn có thể trì hoãn phản ứng khi phanh khẩn.

## 6. Tái lập và kiểm tra

Môi trường thực chạy: Windows, Python **3.13.13**, NumPy **2.5.4**, pytest **9.2.0**; không cần GPU hay tải thêm simulator. Đã chạy `run_all.py check --mssv 2A202603762`, hoàn thành 10 TODO và ba hàm bonus. Bộ test có **21 test PASS**, không skip bonus.

Kết quả kiểm tra cuối: **`python -u verify.py --rerun` đạt 75/75 mục PASS**, mã thoát 0; A/B/C/E, frames và cả bonus D/F đều cho cùng kết quả khi chạy lại. Kiểm tra diff xác nhận chỉ các khối TODO/bonus thay đổi trong file mã được phép sửa và không có lỗi khoảng trắng.

Bốn dự đoán được ghi A/B/C/E trước khi chạy bất kỳ thí nghiệm chính nào. Lệnh sinh kết quả, từ `src/av/`:

```powershell
python -u run_all.py all --mssv 2A202603762 --fallback --bonus
```

Mỗi phần A/B/C/E/D/F có `attempt = 1`; không sửa code sau khi xem eval, không chạy lại để chọn số đẹp. File kết quả do runner sinh hoàn toàn, không sửa tay. Có 25 dòng A, 35 dòng B cộng 30 dòng fallback, 80 dòng C, 50 dòng E, 20 dòng D, 10 dòng F; frames có 1.036 dòng dữ liệu. `verify.py --rerun` chạy lại để kiểm tra tái lập, không thay đổi dự đoán, cấu hình đã chọn hay file kết quả.

Lệnh kiểm tra trên máy hiện tại:

```powershell
$env:PYTEST_DISABLE_PLUGIN_AUTOLOAD = '1'
python -m pytest -q
python -u verify.py --rerun
```

Biến môi trường trên chỉ tắt tự động nạp plugin pytest bên ngoài: plugin LangSmith có sẵn trên máy thiếu `requests_toolbelt`, làm pytest dừng trước khi thu thập test lab nếu không tắt. Không sửa hay bỏ test; trong môi trường sạch chỉ cài `requirements.txt` có thể chạy trực tiếp các lệnh pytest và verify theo README.

## Ghi nhận hỗ trợ

Sử dụng **OpenAI Codex** để đọc README, đặc tả trong docstring và test; hỗ trợ triển khai các TODO/bonus, soạn dự đoán trước thí nghiệm, chạy lệnh kiểm thử/thí nghiệm và viết báo cáo từ các file kết quả do runner sinh. Tài liệu sử dụng là README, RULES, RUBRIC, SUBMISSION, mẫu AV và mã nguồn có sẵn trong repo. Không dùng kết quả hay báo cáo của người khác; không có huấn luyện hoặc gọi VLM bên ngoài. Phần giải thích triển khai ở trên giúp rà soát luồng quyết định và giới hạn của lời giải trước khi nộp.
