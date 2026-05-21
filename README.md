# CHƯƠNG 1. TỔNG QUAN VỀ CÔNG NGHỆ ĐA PHƯƠNG TIỆN

## 1. Khái niệm và định nghĩa

* Media – Phương tiện truyền thông.
* Multimedia – Tổ hợp các phương tiện truyền thông.
* Multimedia Technology (Công nghệ đa phương tiện): Ứng dụng công nghệ thông tin xây dựng ứng dụng đa phương tiện trong lĩnh vực truyền thông.

## 1. Phân loại Multimedia

* Văn bản (Text)
* Âm thanh (Audio)
* Ảnh tĩnh (Still Images)
* Ảnh động (Animation)
* Phim (Video)
* Môi trường tương tác (Interactivity)
* Truyền tải thông tin (Networking)

## 2. Lĩnh vực nghiên cứu trong công nghệ đa phương tiện

* Văn bản (Text):

  * Tìm kiếm thông tin (Search)
  * Lọc nội dung (Content Filter)
  * Mã hóa thông tin
  * OCR

* Âm thanh (Audio):

  * Nén âm thanh (WAV, MP3, …)
  * Lọc nhiễu
  * Phân tích tiếng nói
  * Tổng hợp tiếng nói

* Ảnh tĩnh (Still Images):

  * Nén ảnh (BMP, GIF, JPEG, …)
  * Xử lý ảnh (Image Processing)
  * Phân vùng ảnh
  * Nhận dạng đối tượng trong ảnh

* Ảnh động (Animation):

  * Tạo ảnh động
  * Nén ảnh động

* Phim (Video):

  * Dựng phim
  * Xử lý video
  * Nhận dạng đối tượng trong video

* Môi trường tương tác (Interactivity):

  * GUI
  * NUI

* Truyền tải thông tin (Networking):

  * Gửi nhận thông tin qua mạng
  * Một số chuẩn giao tiếp thông tin
  * Thiết bị kết nối ngoài (RFID, Barcode, …)

## 3. Khái niệm tìm kiếm và trích rút thông tin đa phương tiện trên Internet

* Xây dựng ứng dụng Webcrawler phục vụ lọc tin tự động.
* Xây dựng ứng dụng nhận dạng văn bản sử dụng công nghệ OCR.
* Sử dụng thư viện Text to Speech để xây dựng ứng dụng đọc báo trên mạng.
* Xây dựng ứng dụng hỗ trợ hiển thị thông tin trận đấu trên video.
* Xây dựng phần mềm hướng dẫn sử dụng máy tính bằng mô phỏng chuột và bàn phím.
* Xây dựng ứng dụng điều khiển máy tính từ xa.
* Xây dựng chương trình hỗ trợ biên tập Karaoke.


# CHƯƠNG 2. ÂM THANH VÀ CÔNG NGHỆ XỬ LÝ ÂM THANH

## 1.1. Khái niệm

* Âm thanh trong tự nhiên là sóng âm được tạo ra từ dao động của vật thể và truyền đi trong môi trường truyền âm.
* Âm thanh tiếng nói là sóng âm tạo ra từ dao động của bộ máy phát âm và truyền đi trong môi trường truyền âm.

## 1.1. Đặc trưng âm thanh

* Độ cao
* Độ mạnh
* Độ dài
* Âm sắc

## 2. Các chuẩn nén âm thanh

* MP3 (MPEG 1 Layer 3)
* AAC
* OGG
* RealAudio
* WMA

## 3. Các giải thuật nén âm thanh

### Nén không mất mát thông tin

* Mã hóa Huffman
* Mã hóa Huffman sửa đổi
* Mã hóa số học
* Giải thuật Lempel – Ziv – Welch (LZW)

### Nén có mất mát thông tin

* LPC (Linear Predictive Coding)
* CELP (Code Excited Linear Predictor)

### Nén âm thanh dùng mô hình âm – tâm lý (Psychoacoustics)

* Hệ thống nghe và phát âm của con người
* Che tần số
* Băng giới hạn
* Che nhất thời

### Nén âm thanh JPEG

## 4. Công cụ hỗ trợ xử lý âm thanh

* Phân tích âm thanh
* Tổng hợp âm thanh

## Bài tập chương 2

* Chuẩn MP3
* Chuẩn AAC
* Chuẩn nén OGG
* Chuẩn RealAudio
* Chuẩn WMA
* Giải thuật Lempel – Ziv – Welch (LZW)
* Giải thuật nén âm thanh JPEG

## Nội dung chương 3


## 1. Khái niệm và định nghĩa

* Ảnh là thông tin về vật thể hoặc quang ảnh được con người cảm nhận bằng mắt và hệ thần kinh thị giác.

* Các loại ảnh:

  * Ảnh tự nhiên
  * Ảnh chụp
  * Dữ liệu ảnh

* Xử lý ảnh:

  * Tạo ra ảnh đầu ra thỏa mãn yêu cầu cảm thụ
  * Trích rút đặc trưng của ảnh

### Ảnh tĩnh

* Biểu diễn bởi hàm độ chói của các biến tọa độ trong mặt phẳng ảnh:

  * I(x, y)

### Ảnh động

* Hàm độ chói của các biến tọa độ mặt phẳng và thời gian:

  * I(x, y, t)

## 2. Biểu diễn ảnh số

* Ảnh là mảng hai chiều gồm M hàng và N cột.
* f(x,y) là giá trị mức xám tại tọa độ (x,y).

### Quan hệ lân cận

* Quan hệ 4-lân cận (4-adjacency)
* Quan hệ 8-lân cận (8-adjacency)
* Quan hệ m-lân cận (m-adjacency)

## 2. Kỹ thuật nén ảnh

* Nén ảnh là quá trình giảm thông tin dư thừa trong ảnh.
* Mục đích:

  * Giảm không gian lưu trữ
  * Tiết kiệm băng thông truyền tải

### Hai phương pháp chính

* Kết hợp mã hóa vi sai và mã hóa thống kê.
* Dựa trên biến đổi, phép tính vi phân và mã hóa vi sai.

## Một số kỹ thuật biểu diễn và nén ảnh

* BMP
* GIF
* JPEG
* MPEG
* TIFF
* PNG
* Nén ảnh bằng biến đổi KL

## 3. Video và biểu diễn video

* Video là chuỗi các khung hình có quan hệ thời gian biểu diễn ảnh động.

### Tần số và độ phân giải

* NTSC: 525 dòng, 30 khung hình/giây
* PAL: 625 dòng, 25 khung hình/giây
* SECAM: 625 dòng, 25 khung hình/giây
* Phim: 24 khung hình/giây
* HDTV: 16:9, 720 dòng, 60 khung hình/giây
* SVGA: 72 khung hình/giây, 1024×720 pixel

## 3. Chuẩn nén video

* MJPEG
* MPEG-2
* MPEG-4
* H.264 và H.264+
* H.265 và H.265+

## 3. Công cụ xử lý ảnh và video

* GIMP
* Plug-in C

## Tổng kết chương 3

* Kiến thức cơ bản về hình ảnh và video.
* Kỹ thuật nén ảnh và nén video.
* Các công cụ hỗ trợ nén ảnh và nén video.
# CHƯƠNG 4. CƠ SỞ DỮ LIỆU ĐA PHƯƠNG TIỆN

## Mục tiêu chương 4

* Nắm được các khái niệm cơ bản về cơ sở dữ liệu đa phương tiện và hệ quản trị cơ sở dữ liệu đa phương tiện.
* Thiết kế cơ sở dữ liệu đa phương tiện.
* Sử dụng ngôn ngữ cài đặt cơ sở dữ liệu đa phương tiện.

## Nội dung chương 4

* Khái niệm cơ bản
* Đặc trưng của đối tượng đa phương tiện
* Cấu trúc cơ sở dữ liệu đa phương tiện
* Hệ quản trị cơ sở dữ liệu đa phương tiện
* Một số hệ quản trị cơ sở dữ liệu đa phương tiện

## 1. Khái niệm cơ bản

* Cơ sở dữ liệu đa phương tiện = Cơ sở dữ liệu + Đa phương tiện.
* Cơ sở dữ liệu đa phương tiện là cơ sở dữ liệu có hiệu năng cao, sức chứa lớn, hỗ trợ các kiểu dữ liệu đa phương tiện và quản lý khối lượng lớn thông tin đa phương tiện.

## 1. Định nghĩa cơ sở dữ liệu đa phương tiện

* Hỗ trợ các kiểu dữ liệu đa phương tiện.
* Có khả năng quản lý số lượng lớn đối tượng đa phương tiện.
* Hỗ trợ hiệu năng cao, sức chứa lớn và quản trị lưu trữ hiệu quả.
* Có khả năng của hệ cơ sở dữ liệu truyền thống.
* Có khả năng truy tìm thông tin đa phương tiện.

## 2. Cấu trúc cơ sở dữ liệu đa phương tiện

* Cấu trúc cơ sở dữ liệu đa phương tiện.

## 3. Hệ quản trị cơ sở dữ liệu đa phương tiện

* Hệ quản trị cơ sở dữ liệu đa phương tiện (MDBMS – Multimedia Database Management System) có đầy đủ chức năng của DBMS truyền thống và hỗ trợ các kiểu dữ liệu đa phương tiện.
* Hỗ trợ các phương thức tối ưu hóa:

  * Lưu trữ
  * Truy nhập
  * Đánh chỉ mục
  * Khai thác dữ liệu

## 4. Một số hệ cơ sở dữ liệu đa phương tiện

* PICTION
* QBIC
* CVQL
* VEVA
* V-QBE

## Tổng kết chương 4

* Khái niệm cơ bản về cơ sở dữ liệu đa phương tiện và hệ quản trị cơ sở dữ liệu đa phương tiện.
* Thiết kế cơ sở dữ liệu đa phương tiện.
* Quản trị hệ cơ sở dữ liệu đa phương tiện.

---

# CHƯƠNG 5. THỰC TẾ ẢO

## Nội dung chương 5

* Tổng quan
* Kiến trúc
* Ứng dụng
* Phân loại
* Các thiết bị VR

# I. TỔNG QUAN

## Định nghĩa

* Thực tại ảo (Virtual Reality).

### Theo Coates (1992)

* Hiện thực ảo là mô phỏng điện tử bằng các thiết bị như kính, quần áo và môi trường 3 chiều điện tử cho phép người dùng tương tác.

### Theo Greenbaum (1992)

* Hiện thực ảo là những hình ảnh của thế giới thực được máy tính sinh ra và phản hồi lại chuyển động của con người.
* Tương tác thông qua các thiết bị như loa, kính, găng tay mô phỏng.

### Theo Isdale (1998)

* Là cách hình ảnh hóa, điều khiển và tương tác với máy tính và dữ liệu phức tạp.

### Theo kinh nghiệm con người

* Hiện thực ảo là môi trường truyền dẫn tạo ra cảm nhận cho con người về môi trường mà nó mô tả.

### Một số thuật ngữ khác

* Virtual Worlds
* Virtual Environments
* Immersive VR
* Cyberspace

## Lịch sử phát triển

* 1962: Sensorama.
* 1970: Thể hiện hóa thế giới ảo lên màn hình.
* 1970: Thiết bị Head Mounted Display đầu tiên.
* 1982: Dataglove.
* 1980–1985: Virtual Cockpit.
* 1990–1995: Phổ biến trong phim ảnh và sách báo.
* 2010–nay: Phát triển thiết bị VR cho người dùng phổ thông.

## So sánh VR với các dạng media khác

### Sống động (Vividness)

* Biểu diễn môi trường chính xác.
* Breadth:

  * Visibility
  * Audibility
  * Touch
  * Smell
* Depth:

  * Quality
  * Fidelity

### Tương tác (Interactivity)

* Cho phép người dùng thay đổi môi trường.
* Speed:

  * Update rates
  * Time lag
* Mapping:

  * Text
  * Speech
  * Gestures
  * Gaze
  * Complex behavior patterns

# II. KIẾN TRÚC

## Kiến trúc hệ thống Virtual Environments

* Kiến trúc hệ thống môi trường ảo.

## Thành phần kiến trúc

### Đối tượng, thực thể (Objects, Entities)

* Ô tô, nhà, bầu trời, …
* Tính chất hình học:

  * Shape
  * Color
  * Texture
* Tính chất vật lý:

  * Weight
  * Speed
  * Position

### Người dùng (User)

* Tương tác với môi trường.
* Có thể được nhìn thấy bằng camera.
* Có avatar trong thế giới ảo.
* Có thể nghe, nói (voice recognition).
* Có thể di chuyển (gesture recognition).

### Thành phần khác

* Multi-user
* Network connection

### Mô phỏng (Simulation)

* Điều khiển ứng dụng.
* Điều khiển sự kiện.
* Mô phỏng theo tính chất vật lý đối tượng.

### Thế giới, môi trường (World)

* Kết nối các thành phần thành một môi trường hoạt động.

## Đặc điểm của VR

* Thế giới lý tưởng sinh ra bởi máy tính.
* Giống thật về hình dáng.
* Tương tác với người dùng giống thế giới thực.

### Hòa nhập (Immersion)

* Người dùng có cảm giác tồn tại trong môi trường ảo thay vì quan sát nó.

## Đặc điểm thực tế của hiện thực ảo

* Tạo cảm giác hòa nhập.
* Cho phép tương tác với đối tượng trong cảnh.

### Các giác quan trong VR

* Nhìn và nghe (Sight & Sound)
* Xúc giác (Haptic interfaces)
* Vị giác và khứu giác
* Giác quan thứ 6

## Công nghệ trong VR

* Visual Displays
* Tracking Systems
* Computation Systems
* Haptic Devices
* Audio Systems

## Cảm nhận môi trường ảo

### Các giác quan

* Hearing
* Sight
* Touch
* Smell
* Taste
* Kinesthesia
* Proprioception

### Monoscopic cues

* Relative size
* Interposition and occlusion
* Perspective distortion
* Lighting and shadows
* Texture gradient
* Motion parallax

### Binocular (stereoscopic) cues

* Stereo disparity
* Convergence

## Yêu cầu của thực tại ảo

* Cảnh phụ thuộc điểm nhìn của người dùng.
* Xác định vị trí mắt và đầu bằng thiết bị theo dõi.
* Hiển thị cảnh 3D.

### Stereo vision

* Hai mắt nhận hai hình ảnh khác nhau tạo cảm giác 3D.

### Tương tác

* Theo dõi vị trí đầu/mắt.
* Tác động trực tiếp lên môi trường.

# III. ỨNG DỤNG

## Khảo cổ học

* Tái tạo di tích lịch sử đã bị phá hủy hoặc không còn tồn tại.

## Đào tạo, huấn luyện

* Rèn luyện trước khi sử dụng thiết bị thật.

## Viễn tưởng

* Kiến tạo khung cảnh không có thật.

## Giải trí

* Ứng dụng trong trò chơi, phim ảnh.

# IV. PHÂN LOẠI

## Window on a World (WoW)

* Hiển thị thế giới ảo qua màn hình như một cửa sổ nhìn vào thế giới ảo.
* Yêu cầu hình ảnh, âm thanh và hành động giống thật.

## Ánh xạ video (Video Mapping)

* Kết hợp video người dùng với đồ họa 2D/3D.
* Hiển thị thế giới 3D trên màn hình.
* Sử dụng chuột và bàn phím để tương tác.

### Ưu điểm

* Chi phí thấp.
* Dùng được với PC thông dụng.
* Phù hợp ứng dụng đại trà.

## Thế giới thực bổ sung (Augmented Reality)

* Kết hợp đồ họa với thế giới thực.
* Kết hợp dữ liệu máy tính với dữ liệu thực tế.

## Hiện diện ảo (Presence)

* Cảm nhận tâm lý xuất hiện trong môi trường hòa nhập.

### Ứng dụng

* Telepresence
* Teleoperate

## Telepresence

* Sử dụng công nghệ tạo cảm giác người dùng ở vị trí khác.
* Kết nối cảm biến từ xa với cảm giác của người điều khiển.

### Ứng dụng

* Điều khiển robot
* Chữa cháy
* Phẫu thuật
* Nghiên cứu biển sâu
* Nghiên cứu vũ trụ

## Hòa nhập (Immersion)

* Tạo cảm giác hòa nhập giữa người dùng và môi trường.
* Người dùng là một phần của thế giới ảo.

## Phân loại môi trường VR

### 1. Immersive Virtual Environments

* Đối tượng tương tác độc lập với thế giới thật.
* Cảnh ảo phản ứng với hành động người dùng.

### 2. Semi-Immersive Virtual Environments

* Đối tượng tác động lên cả môi trường thật và ảo.
* Tác động lên môi trường thật hạn chế.

### 3. Non-Immersive Virtual Environments

* Cảnh 3D là một phần của thế giới thật.
* Ít quan hệ với môi trường ảo.

# V. CÁC THIẾT BỊ VR

## Mô hình phần cứng chung

* Input / Output
* Visual
* Audio
* Haptic
* Collision Detection
* Physical Simulation and Animation

## Hệ thống VR cơ bản

* Glove
* Glove Tracker
* Voice Recognition
* Graphics Processor
* VE Database
* Machine Intelligence
* Video Camera
* Haptics
* Host Computer
* Real-time OS
* Motion Analysis
* 3D Sound Processor
* Tracker System
* Head-mounted Display (HMD)
* Headphones
* Microphone

## Màn hình và thiết bị tương tác

### Visual Displays

* Head Mounted Displays (HMD)
* Projection Displays

### Acoustic Displays

* Multi-Channel Sound Systems
* Convolution Processors

### Haptic Displays

* Robot Arms
* Active Joysticks
* Vibrotactile Devices

## Head Mounted Display (HMD)

* Thiết bị đeo đầu hiển thị hình ảnh ảo.

## CAVE Automatic Virtual Environment

* Hệ thống môi trường ảo sử dụng trình chiếu.

## Haptic Display

* Thiết bị phản hồi xúc giác.

## Các loại thiết bị Haptic

* Thiết bị xác định vị trí và hướng tay.
* Thiết bị phản hồi lực và mô-men.
* Thiết bị xúc giác.
* Thiết bị tạo kích thích nóng/lạnh.

## Các giao diện cảm nhận

* Giao diện cảm nhận.

## Các giao diện động học

* Giao diện động học.
