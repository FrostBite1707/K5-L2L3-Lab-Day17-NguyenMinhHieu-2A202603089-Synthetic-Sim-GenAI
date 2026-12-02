# Ảnh sinh bằng AI

- Model / công cụ: Gemini image generation (qua Antigravity `image-generator`, độ phân giải `1376×768`), thay thế cho lô thử nghiệm ban đầu bằng `stable-diffusion-v1-5` trên Colab do ảnh SD 1.5 bị biến dạng người/xe nặng.
- Prompt (ghi các prompt đã dùng):
  - `G1`: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` (đa dạng thời điểm sáng/trưa/chiều, màu xe buýt và góc trẻ em bước ra).
  - `G2`: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` (người đi bộ mặc áo mưa/che ô qua vạch kẻ đường, xe máy và ô tô phản chiếu trên mặt đường ướt).
  - `G3`: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` (ngõ hẹp ban ngày kiểu Hà Nội/TP.HCM, ô tô đỗ lề đường, người đi bộ và xe máy).
  - `G4`: `dashcam photo, Vietnamese road in dense fog or strong sun glare/backlight, bus and cars ahead, person on roadside` (3 ảnh sương mù dày + 2 ảnh ngược sáng nắng gắt).
  - `G5`: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` (giờ tan tầm đông đúc với xe buýt, ô tô, nhiều xe máy và người đi bộ).
- Số ảnh sinh ra: 25 ảnh (lô chính thức; đã loại bỏ 25 ảnh thử nghiệm SD 1.5 trước đó) · Số ảnh giữ lại: 25 ảnh (5 ảnh/nhóm × 5 nhóm).
- Lỗi thường gặp ở ảnh AI: Chữ trên biển hiệu, biển số xe hoặc bảng tuyến xe buýt đôi khi sai chính tả khi nhìn gần; một số người/xe ở nền rất xa hơi mờ; cảnh quá đông (`G5`) có nhiều xe máy chen chúc khiến việc tách box `person` cho người lái xe hai bánh dễ chồng lấn.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn CARLA: Độ chân thực hình ảnh, hiệu ứng mưa rơi, phản chiếu mặt đường ướt, sương mù dày và ngược sáng tự nhiên hơn hẳn; tái hiện sát bối cảnh giao thông Việt Nam (ngõ hẹp, xe máy, biển hiệu, xe buýt nội đô) và bổ sung được các ca hiếm còn thiếu như trẻ em ló ra sau xe buýt đỗ hoặc giờ tan tầm.
  - Kém CARLA: Không tự sinh được nhãn ground truth (bounding box, instance/semantic mask, visibility) mà phải gán thủ công; không kiểm soát chính xác được khoảng cách/góc đặt camera/vật thể theo tham số và không tạo được chuỗi frame liên tiếp nhất quán như mô phỏng 3D.
