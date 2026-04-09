# Individual reflection — Nguyễn Huy Tú (2A202600170)

## 1. Role

Trong dự án này, em tham gia ở cả phần định hướng giải pháp và triển khai sản phẩm hoàn chỉnh. Ở giai đoạn đầu, em xây dựng giao diện chatbot bằng Stitch để nhanh chóng hình dung luồng tương tác và thống nhất trải nghiệm người dùng. Song song với đó, em đề xuất hướng chia nhỏ phần core chatbot để các thành viên phát triển theo nhiều cách khác nhau nhằm so sánh hiệu quả.

Sau khi nhóm đánh giá các hướng tiếp cận và chọn phần của Vương để phát triển tiếp, em tiếp tục phụ trách xây dựng backend và frontend hoàn chỉnh dựa trên core chatbot đó, đồng thời thực hiện đóng gói hệ thống bằng Docker để thuận tiện cho chạy thử và triển khai.

## 2. Đóng góp cụ thể

- Xây dựng giao diện chatbot ban đầu bằng Stitch để định hình bố cục, luồng hội thoại và trải nghiệm sử dụng.
- Đề xuất để Anh và Trung xây dựng core chatbot theo hướng RAG dùng embedding model.
- Đề xuất Vương xây dựng core chatbot theo hướng RAG kết hợp keyword search.
- Đề xuất Phước thử hướng tree of graph để nhóm có thêm cơ sở so sánh giữa các phương án.
- Tham gia trao đổi, so sánh ưu nhược điểm giữa các cách tiếp cận để nhóm lựa chọn giải pháp phù hợp nhất.
- Sau khi nhóm chọn hướng của Vương, em dựa trên phần core đó để xây dựng backend hoàn chỉnh, kết nối xử lý truy vấn, tìm kiếm và phản hồi.
- Xây dựng frontend hoàn chỉnh cho hệ thống chatbot, kết nối với backend để tạo thành sản phẩm có thể sử dụng được.
- Đóng gói toàn bộ hệ thống bằng Docker để giúp việc chạy môi trường ổn định và thuận tiện hơn.

## 3. SPEC mạnh/yếu

Điểm mạnh của SPEC là nhóm xác định được tương đối rõ mục tiêu sản phẩm, bài toán cần giải quyết và có hướng tiếp cận thực tế bằng cách cho nhiều thành viên thử nhiều giải pháp core chatbot khác nhau. Cách làm này giúp nhóm không bị phụ thuộc vào một giả định ban đầu, đồng thời có cơ sở để chọn phương án phù hợp hơn với dữ liệu và thời gian thực hiện.

Điểm yếu là ở giai đoạn đầu một số phần spec và canvas vẫn còn thiên về ý tưởng, chưa đủ chi tiết ở mức technical spec, nên trong quá trình làm cần bổ sung thêm nhiều quyết định về kiến trúc, API, luồng xử lý và tiêu chí đánh giá giữa các phương án. Nếu đặc tả chặt hơn từ sớm thì việc phối hợp và so sánh giữa các hướng tiếp cận sẽ nhanh hơn.

## 4. Đóng góp khác

Ngoài phần lập trình, em còn tham gia vào quá trình brainstorm ý tưởng, thảo luận spec, chỉnh lại các hướng triển khai để phù hợp với tiến độ và khả năng tích hợp thành một hệ thống thống nhất. Em cũng tham gia kết nối các phần rời rạc thành sản phẩm hoàn chỉnh hơn, thay vì chỉ dừng ở mức thử nghiệm core.

## 5. Điều học được

Qua dự án này, em học được rằng với bài toán chatbot có truy xuất tri thức, việc thử nhiều hướng tiếp cận song song là cần thiết vì mỗi phương pháp có điểm mạnh riêng. Em hiểu rõ hơn về cách đánh giá một hệ RAG không chỉ ở độ đúng của câu trả lời mà còn ở độ ổn định, tốc độ phản hồi, khả năng tích hợp và chi phí triển khai.

Em cũng học thêm về quy trình phát triển sản phẩm hoàn chỉnh: từ phác thảo giao diện, xây dựng spec, chọn giải pháp core, triển khai backend và frontend, kiểm thử luồng hoạt động, đến đóng gói bằng Docker. Bên cạnh đó, em thấy rõ giá trị của việc dùng công cụ AI đúng chỗ để tăng tốc công việc, nhưng vẫn phải kiểm chứng thủ công trước khi đưa vào sản phẩm.

## 6. Nếu làm lại

Nếu làm lại, em sẽ đầu tư nhiều hơn cho phần technical spec ngay từ đầu, đặc biệt là tiêu chí đánh giá giữa các hướng core chatbot, thiết kế API, cấu trúc dữ liệu và kế hoạch kiểm thử. Em cũng sẽ chuẩn hóa quy trình benchmark sớm hơn để việc lựa chọn giữa embedding-based RAG, keyword search và các hướng khác được định lượng rõ ràng hơn.

Ngoài ra, em sẽ tổ chức phần frontend, backend và test automation theo kế hoạch song song sớm hơn để giảm thời gian chỉnh sửa khi tích hợp cuối kỳ.

## 7. AI giúp gì / AI sai gì

AI hỗ trợ khá nhiều trong dự án này. Em dùng AI để xây dựng giao diện chatbot với Stitch. Em dùng Codex để xây dựng backend và frontend, test các chức năng và các luồng tự động với Playwright MCP và đóng gói ứng dụng.

Tuy nhiên, AI không phải lúc nào cũng đúng. Một số gợi ý về kiến trúc, spec hoặc cách triển khai còn khá chung chung, đôi khi chưa sát với codebase hoặc dữ liệu thực tế của nhóm. Vì vậy, em phải kiểm tra lại, chọn lọc và điều chỉnh trước khi áp dụng. Điều em rút ra là AI rất hữu ích để tăng tốc suy nghĩ và triển khai, nhưng con người vẫn phải chịu trách nhiệm đánh giá tính phù hợp và độ chính xác cuối cùng.
