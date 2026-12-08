# Hướng Dẫn Sử Dụng Janzeer

Chào mừng bạn đến với Janzeer. Janzeer là một blockchain — một sổ cái dùng chung, chống giả mạo, ghi lại ai sở hữu những gì — với tổng lượng coin cố định và một chiếc ví thuộc về riêng bạn. Hướng dẫn này giải thích bằng ngôn ngữ dễ hiểu cách thiết lập ví, gửi và nhận coin, vận hành một validator nếu muốn để góp phần bảo vệ mạng lưới, và giữ an toàn cho tài sản của bạn. Bạn không cần có nền tảng kỹ thuật; mỗi thuật ngữ đều được giải thích ngay lần đầu xuất hiện.

## Janzeer Là Gì

Janzeer là một hệ thống tiền số. Nguồn cung coin **cố định** — chính xác là **100.000.000** coin — và không bao giờ có coin mới được tạo ra từ hư không. Mọi coin sẽ từng tồn tại đều đã tồn tại; mạng lưới chỉ có thể di chuyển chúng, không thể in thêm. Điều này khác với tiền thông thường, nơi ngân hàng trung ương có thể phát hành thêm bất cứ khi nào họ muốn.

Janzeer cũng **không lưu ký (non-custodial)**. Đây là ý tưởng quan trọng nhất trong hướng dẫn này, nên chúng tôi nói thẳng: **chỉ bạn, và duy nhất bạn, nắm giữ chìa khoá của số coin của mình.** "Khoá" là một bí mật chứng minh coin thuộc về bạn và cho phép bạn chi tiêu chúng. Với Janzeer, bí mật đó chỉ tồn tại trong ví của bạn, trên thiết bị của chính bạn. Mạng lưới — các máy tính vận hành Janzeer — không bao giờ nhìn thấy nó, không bao giờ lưu trữ nó, và không bao giờ có thể sử dụng nó. Mặt trái là không có "công ty" nào để bạn gọi điện khôi phục tài khoản. Bạn chính là ngân hàng của mình. Hướng dẫn này sẽ nhiều lần quay lại ý nghĩa của điều đó đối với việc giữ coin an toàn.

Một lưu ý nhỏ về tên gọi: trong phần mềm, đồng coin không có ký hiệu ticker phục vụ tiếp thị. Chúng tôi chỉ đơn giản gọi nó là **đồng coin** (đôi khi là "coin gốc").

## Ví Của Bạn

**Ví** là ứng dụng nắm giữ các khoá của bạn và cho phép bạn gửi, nhận và quản lý coin. Vì Janzeer không lưu ký, ví thực hiện mọi công việc nhạy cảm ngay trên thiết bị của bạn.

### Tạo Ví Mới

Khi tạo một ví mới, ví sẽ sinh ra một **cụm từ khôi phục** — còn gọi là **cụm từ hạt giống (seed phrase)** hay **cụm từ ghi nhớ (mnemonic)**. Đây là danh sách **12 từ tiếng Anh thông thường** theo một thứ tự cụ thể, ví dụ: `ribbon lake forest ...`. 12 từ đó *chính là* ví của bạn. Từ chúng, thiết bị của bạn có thể dựng lại mọi khoá và địa chỉ mà bạn sở hữu.

Khi tạo ví, bạn bắt buộc phải:

1. **Viết 12 từ xuống** giấy, đúng thứ tự, và cất ở nơi an toàn, riêng tư. Nhiều người viết hai bản và cất ở hai nơi an toàn khác nhau.
2. **Không bao giờ gõ chúng vào một trang web, chia sẻ chúng, hay chụp ảnh chúng.** Bất kỳ ai có 12 từ của bạn đều có thể lấy hết coin của bạn.
3. Hiểu rằng **cụm từ không thể khôi phục lại được.** Không ai — không phải mạng lưới Janzeer, không phải nhà phát triển ví, không phải bất kỳ bộ phận hỗ trợ nào — có bản sao của nó. Nếu bạn làm mất cụm từ và mất luôn thiết bị, số coin sẽ biến mất vĩnh viễn.

Điều này nghe có vẻ nghiêm ngặt, nhưng đó là cái giá của việc thực sự kiểm soát tiền của chính mình: không có bên thứ ba nào có thể khoá bạn ở ngoài, đóng băng tiền của bạn, hay tịch thu chúng — và cũng không có bên thứ ba nào có thể cứu bạn nếu bạn làm mất cụm từ của mình.

### Khôi Phục Từ Cụm Từ Khôi Phục

Nếu bạn đổi điện thoại mới, làm mất thiết bị, hoặc muốn dùng ví ở một nơi khác, bạn có thể **khôi phục** ví bằng cách nhập đúng 12 từ đó, đúng thứ tự, vào một ví Janzeer mới. Ví sẽ dựng lại chính xác các khoá và địa chỉ của bạn, và số dư của bạn sẽ xuất hiện trở lại (coin chưa bao giờ nằm trên thiết bị — chúng sống trên blockchain; cụm từ chỉ chứng minh chúng là của bạn). Đây là lý do cụm từ có quyền lực lớn đến vậy, và cũng là lý do nó phải được bảo vệ cẩn thận đến vậy.

### Mật Khẩu Và Kho Mã Hoá Của Bạn

Trên một thiết bị, việc gõ 12 từ mỗi lần sẽ rất phiền, nên ví lưu trữ chúng giúp bạn trong một **kho mã hoá (encrypted vault)** — một hộp chứa bị khoá trên thiết bị của bạn — và bảo vệ nó bằng một **mật khẩu** do bạn chọn.

- **Mật khẩu** mở khoá ví trên *thiết bị này*. Nó xáo trộn (mã hoá) cụm từ đã lưu của bạn để người nhặt được điện thoại của bạn không thể đọc được nó.
- **Cụm từ khôi phục** là bản sao lưu tối thượng. Nếu bạn quên mật khẩu hoặc mất thiết bị, mật khẩu sẽ không giúp được gì cho bạn — chỉ 12 từ mới có thể đưa ví của bạn trở lại trên một thiết bị mới.

Tóm lại: mật khẩu bảo vệ việc sử dụng hằng ngày; cụm từ khôi phục là bản sao lưu thực sự, tối thượng. Hãy chọn một mật khẩu mạnh, và vẫn viết cụm từ ra giấy.

### Địa Chỉ Của Bạn

**Địa chỉ** của bạn giống như một số tài khoản mà bạn chia sẻ với người khác để họ gửi coin cho bạn. Nó trông như một chuỗi chữ cái và chữ số bắt đầu bằng `0x`, ví dụ `0x06e1c0fa9955a700876f8cb0acc7f13fba9fb8ba`.

- Chia sẻ địa chỉ của bạn công khai là an toàn — nó chỉ cho phép người khác *gửi* coin cho bạn, không bao giờ cho phép họ chi tiêu coin của bạn.
- Địa chỉ của bạn được tạo ra từ các khoá của bạn, mà các khoá lại đến từ cụm từ khôi phục, nên nó luôn quay trở lại khi bạn khôi phục ví.
- Ví hiển thị địa chỉ ở dạng **trộn chữ hoa chữ thường** (một số chữ viết hoa, một số viết thường), ví dụ `0x06E1c0Fa9955a700876F8Cb0acc7F13fbA9fb8Ba`. Đây là một **mã kiểm tra (checksum)** tích hợp sẵn giúp phát hiện lỗi gõ sai. Bạn vẫn có thể dán một địa chỉ viết thường toàn bộ và nó sẽ được chấp nhận — dạng trộn hoa thường chỉ nhằm bảo vệ bạn khỏi các ký tự gõ nhầm.

## Gửi Và Nhận Coin

### Nhận Coin

Để nhận coin, hãy đưa cho người gửi **địa chỉ** của bạn (ở trên). Khi giao dịch của họ được xác nhận, coin sẽ xuất hiện trong số dư của bạn. Bạn không cần làm gì thêm.

### Gửi Coin

Để gửi coin, ví sẽ yêu cầu bạn hai thứ:

1. **Địa chỉ của người nhận** — hãy dán cẩn thận, hoặc quét mã QR của họ. Luôn kiểm tra lại; giao dịch không thể đảo ngược.
2. **Số lượng** muốn gửi. Số lượng nhỏ nhất bạn có thể gửi là **0.1** coin. (Coin có thể chia rất nhỏ — tới 8 chữ số thập phân — nhưng một lần chuyển thông thường tối thiểu là 0.1.) Ngoại lệ duy nhất: nếu bạn đính kèm một **ghi chú (memo)** (một lời nhắn ngắn, xem bên dưới), bạn có thể gửi kèm một lượng nhỏ hơn mức đó.

Bạn cũng sẽ phải trả một khoản **phí** nhỏ (xem bên dưới). Ví dựng giao dịch, ký nó bằng khoá của bạn *ngay trên thiết bị của bạn*, và gửi nó lên mạng lưới. Bạn không bao giờ tiết lộ khoá của mình trong quá trình này — mạng lưới chỉ nhận được bằng chứng rằng bạn đã uỷ quyền cho khoản thanh toán.

### Khoản Phí

Mỗi giao dịch bao gồm một khoản **phí** nhỏ giúp vận hành mạng lưới và thưởng cho những người tạo khối. **Phí tối thiểu là 0.01** coin. Hầu hết các lần chuyển đều dùng mức tối thiểu này.

### "Đã Xác Nhận" Nghĩa Là Gì

Sau khi bạn gửi, mạng lưới gom các giao dịch vào một **khối (block)** — một lô giao dịch được mạng lưới đồng thuận — và thêm nó vào chuỗi. Janzeer có **tính chung cuộc trong một khối (single-block finality)**: một khi giao dịch của bạn nằm trong một khối mà mạng lưới đồng thuận, nó là **cuối cùng và không thể đảo ngược**. Không cần chờ "thêm xác nhận" như trên một số blockchain khác; một khối là đủ. Khi ví của bạn hiển thị giao dịch là **đã xác nhận (confirmed)**, tức là nó đã xong.

### Nếu Một Lần Chuyển Mãi Chưa Xong — Tăng Tốc

Một lần chuyển thông thường được xác nhận trong vòng chưa đầy một phút. Nếu mạng lưới đang bận, hoặc một lần chuyển được gửi với phí quá thấp, nó có thể phải chờ trong hàng đợi — ví của bạn liệt kê nó trong mục **Đang chờ (Pending)**, và số tiền bị giữ lại (chưa chi tiêu được, nhưng cũng chưa rời khỏi tài khoản của bạn). Trong lúc nó chờ, các lần chuyển sau của bạn phải xếp hàng phía sau nó.

Bạn có hai lựa chọn:

- **Chờ.** Một lần chuyển không được xác nhận trong vòng **sáu giờ** sẽ bị mạng lưới tự động loại bỏ; số tiền bị giữ sẽ chi tiêu lại được và bạn không bị tính phí gì cả.
- **Tăng tốc (Speed up).** Mở lần chuyển đang chờ và chọn **Speed up**. Ví ký lại *chính* lần chuyển đó — cùng người nhận, cùng số lượng, cùng ghi chú — với một **mức phí cao hơn** do bạn chọn (ví gợi ý gấp đôi phí cũ). Mạng lưới giữ lại phiên bản nào trả phí cao hơn và loại bỏ phiên bản còn lại, nên **bạn chỉ trả mức phí mới, không bao giờ trả cả hai**. Tăng tốc không thể thay đổi người nhận hay số lượng, và không thể huỷ một lần chuyển đã được xác nhận.

Phí tối thiểu (0.01 JNZ) là đủ dùng mỗi khi mạng lưới không tắc nghẽn; phí cao hơn chỉ có ý nghĩa khi nhiều lần chuyển cạnh tranh nhau cho cùng một khối.

### Đọc Số Dư Của Bạn

**Số dư** của bạn là lượng coin bạn có thể chi tiêu ngay lúc này. Ví hiển thị nó cho bạn. Vài điều cần biết:

- Coin bạn vừa gửi nhưng chưa được xác nhận đã được để riêng ra, nên số dư khả dụng phản ánh đúng những gì thực sự còn dùng được.
- Ví cũng hiển thị **nonce** của bạn — một bộ đếm đơn giản cho biết bạn đã gửi bao nhiêu giao dịch. Bạn không cần quản lý nó; ví tự động dùng nó để giữ các giao dịch của bạn đúng thứ tự và ngăn bất kỳ ai phát lại một khoản thanh toán cũ.

## Token

Bên cạnh coin gốc, Janzeer cho phép mọi người tạo **token** của riêng họ. Token là một đồng coin tuỳ chỉnh — với tên và ký hiệu riêng — mà bất kỳ ai cũng có thể nắm giữ và gửi đi, giống như coin gốc. Token sống trên *cùng* một blockchain với coin gốc, nhưng chúng hoàn toàn **tách biệt** với coin gốc.

Điều quan trọng nhất cần hiểu là: **một token có nguồn cung riêng, không liên quan gì đến coin gốc.** Việc tạo một token, hay tạo thêm token đó, không bao giờ tạo ra bất kỳ coin gốc nào. Nguồn cung cố định **100.000.000** coin gốc không bị đụng tới — token chỉ đơn giản là một thứ riêng của nó, được theo dõi trên cùng một sổ cái.

### Nắm Giữ Và Gửi Token

Bạn không cần phải là một nhân vật đặc biệt nào để dùng token. **Bất kỳ ai cũng có thể nhận và gửi một token mà họ nắm giữ**, đúng như cách bạn nhận và gửi coin gốc. Nếu ai đó gửi cho bạn một token, nó xuất hiện trong ví của bạn, và bạn có thể gửi tiếp nó tới bất kỳ địa chỉ nào.

### Tạo Một Token

Tạo một token *mới* là việc duy nhất người dùng thông thường không làm được: **chỉ validator** (một nhà vận hành node đã đăng ký — xem "Vận Hành Validator" bên dưới) mới có thể tạo token. Khi tạo, họ chọn:

- một **ký hiệu (symbol)** (một mã ngắn, như `GOLD`) và một **tên**,
- số **chữ số thập phân** mà token có thể chia nhỏ tới,
- một **nguồn cung tối đa** (mức trần mà token không bao giờ vượt qua), và
- một **lượng khởi đầu** tuỳ chọn để tạo ngay cho chính họ.

### Bạn Có Thể Làm Gì Với Token

Có năm hành động với token. Ai làm được hành động nào tuỳ thuộc vào hành động đó:

| Hành động | Nó làm gì | Ai có thể làm |
|---|---|---|
| **Tạo (Create)** | Tạo một token hoàn toàn mới (đặt ký hiệu, tên, số thập phân và nguồn cung tối đa) | **Chỉ validator** |
| **Đúc thêm (Mint)** | Tạo thêm một token đã có (tới mức trần của nó) | Chỉ **người tạo** token |
| **Đốt (Burn)** | Huỷ vĩnh viễn một phần của một token | Chỉ **người tạo** token |
| **Đổi mức trần (Change cap)** | Điều chỉnh nguồn cung tối đa của một token | Chỉ **người tạo** token |
| **Chuyển (Transfer)** | Gửi token bạn nắm giữ tới một địa chỉ khác | **Bất kỳ ai** đang có số dư |

Tóm lại: chỉ validator mới có thể *tạo* một token, và chỉ người tạo đó mới có thể *đúc thêm*, *đốt*, hoặc *đổi mức trần* của token của chính mình — nhưng *bất kỳ ai* nắm giữ một ít token đều có thể *gửi* nó đi.

### Phí Token

Mọi hành động với token vẫn trả **phí bằng coin gốc** (không bao giờ bằng chính token đó). Các mức phí là:

- **Tạo** một token tốn **5** coin.
- **Đúc thêm, đốt, đổi mức trần, hoặc chuyển** một token tốn **0.01** coin cho mỗi hành động.

Ví luôn hiển thị cho bạn mức phí chính xác trước khi bạn xác nhận một hành động.

### Token Trong Ví Của Bạn

Ví của bạn có một tab **Tokens**. Ở đó bạn sẽ thấy mọi số dư của mình tại một chỗ — coin gốc *và* từng token bạn nắm giữ — cùng với một biểu mẫu đơn giản nơi bạn chọn một hành động (như Chuyển) và điền các chi tiết. Sau khi bạn xác nhận một hành động, ví **tự làm mới** một khi giao dịch được xác nhận trên mạng lưới, thường là một hoặc hai khối sau đó, nên các số dư mới của bạn xuất hiện mà bạn không cần làm gì thêm.

## Vận Hành Validator

Janzeer được duy trì hoạt động bởi các thành viên gọi là **validator**. Đây là các máy tính (do cá nhân hoặc tổ chức vận hành) luân phiên nhau tạo khối và xác nhận giao dịch của mọi người. Không có bỏ phiếu, không có uỷ quyền (delegation), và không có staking: bạn không thể "cho vay" coin của mình cho một validator để hưởng một phần phần thưởng của nó. Phần thưởng là tiền công cho *công việc* vận hành mạng lưới, và chúng thuộc **100% về validator đã tạo ra khối**. Nếu bạn chỉ đơn giản nắm giữ coin, bạn không bao giờ cần nghĩ đến validator — phần này chỉ dành cho những người nắm giữ muốn tự vận hành một validator.

### Cách Trở Thành Validator

Trở thành validator là **không cần cấp phép (permissionless)** — không ai phải phê duyệt bạn và không có cuộc bầu chọn nào để thắng. Bạn cần hai thứ:

1. **Vận hành một node Janzeer.** Đây là phần mềm tạo và kiểm chứng các khối. Việc thiết lập một node là một công việc kỹ thuật; xem Hướng Dẫn Vận Hành Node (Operator Guide) để biết hướng dẫn đầy đủ.
2. **Đăng ký nó** bằng cách gửi một **giao dịch đăng ký** (một giao dịch "validator") từ ví của bạn. Chỉ riêng việc đăng ký là đủ để bạn được nhận — không cần thu thập phiếu bầu nào.

Đăng ký có một chi phí cụ thể:

- Một **khoản phí 3** coin (phí cố định cho một giao dịch đăng ký).
- Một **khoản đặt cọc 2000** coin chuyển vào kho bạc của mạng lưới và **không được hoàn lại**. Khoản đặt cọc này là thứ giữ cho tập hợp validator trung thực và khó bị làm ngập bởi các danh tính giả — nó là cái giá của một ghế ngồi, không phải một khoản stake bạn được nhận lại.

Hãy chắc chắn bạn hiểu rằng khoản đặt cọc 2000 **mất vĩnh viễn** ngay khoảnh khắc bạn đăng ký. Nó không được trả lại khi bạn ngừng làm validator.

### Cách Kiếm Thu Nhập Khi Làm Validator

Khi đến lượt validator của bạn và nó tạo ra một khối, ví của validator của bạn nhận toàn bộ phần thưởng của khối đó, cộng thêm một phần phí từ các giao dịch trong khối đó. Không có hoa hồng để chia và không có người uỷ quyền nào để trả — validator tạo khối giữ lại tất cả. Bạn kiếm thu nhập bằng cách làm công việc giữ cho chuỗi sống, không phải bằng cách khoá coin lại.

### Rút Lui (Exit)

Nếu bạn muốn ngừng làm validator, bạn gửi một **giao dịch rút lui (exit transaction)** để cho validator của mình nghỉ một cách êm đẹp. Nó sẽ bị loại khỏi đội hình đang hoạt động tại lần thay đổi định kỳ tiếp theo, nên nó ngừng được phân lượt một cách sạch sẽ. Rút lui tốn mức phí tối thiểu thông thường là **0.01**. Xin nhắc lại: rút lui **không** trả lại khoản đặt cọc 2000 của bạn — nó không được hoàn lại theo thiết kế.

> Nói một cách dễ hiểu: vận hành validator là một công việc, không phải một sản phẩm đầu tư. Bạn bỏ ra một khoản đặt cọc không hoàn lại, vận hành phần cứng đáng tin cậy, và được trả công cho các khối bạn tạo ra. Không có cách nào để kiếm thu nhập chỉ bằng cách nắm giữ hay "uỷ quyền" coin.

## Phí Và Giới Hạn Nhìn Nhanh

| Hạng mục | Giá trị | Ý nghĩa dễ hiểu |
|---|---|---|
| Nguồn cung coin tối đa | **100.000.000** | Tổng lượng sẽ từng tồn tại; không bao giờ tăng. |
| Số lượng gửi tối thiểu | **0.1** | Lần chuyển thông thường nhỏ nhất (nhỏ hơn được phép nếu bạn đính kèm ghi chú). |
| Phí tối thiểu | **0.01** | Mức phí nhỏ nhất cho một giao dịch. |
| Phí đăng ký validator | **3** | Phí để đăng ký một node làm validator. |
| Đặt cọc validator | **2000** | Trả vào kho bạc khi đăng ký; **không hoàn lại**. |
| Phí tạo token | **5** | Phí tạo một token mới (chỉ validator); trả bằng coin gốc. |
| Phí hành động token (đúc thêm/đốt/đổi mức trần/chuyển) | **0.01** | Phí cho bất kỳ hành động token nào khác; trả bằng coin gốc. |
| Ghi chú (memo) tuỳ chọn | tối đa **256 bytes** | Một lời nhắn ngắn bạn có thể đính kèm vào một lần chuyển. |

**Ghi chú (memo)** là một lời nhắn ngắn tuỳ chọn (tối đa 256 bytes — khoảng 256 ký tự) mà bạn có thể đính kèm vào một lần chuyển, ví dụ một mã tham chiếu hay một lời cảm ơn. Nó hoàn toàn không bắt buộc.

## Bảo Mật Và An Toàn

Làm ngân hàng của chính mình rất quyền lực, nhưng điều đó có nghĩa là an toàn nằm trong tay bạn. Vài quy tắc sẽ giữ bạn được bảo vệ:

- **Giữ cụm từ khôi phục của bạn hơn tất cả mọi thứ.** 12 từ đó là quyền kiểm soát hoàn toàn đối với coin của bạn. Giữ chúng ngoại tuyến, trên giấy, ở một nơi an toàn. Không bao giờ lưu chúng trong ảnh chụp màn hình, email, ghi chú đám mây, hay đoạn chat.
- **Mạng lưới không thể khôi phục cụm từ cho bạn.** Không có tính năng "quên mật khẩu" cho cụm từ. Nếu nó bị mất cùng với thiết bị của bạn, coin không thể khôi phục được. Hãy sao lưu nó trước khi bạn đưa giá trị thật vào ví.
- **Không ai hợp pháp sẽ bao giờ hỏi cụm từ của bạn.** Không phải nhân viên hỗ trợ, không phải một đợt "airdrop", không phải chương trình tặng quà, không phải một đợt "xác minh" ví. Bất kỳ ai hỏi đều đang cố đánh cắp của bạn. Hãy rời đi.
- **Kiểm tra kỹ địa chỉ trước khi gửi.** Giao dịch là cuối cùng và không thể đảo ngược. Dán vào, rồi kiểm tra các ký tự đầu và cuối; quét mã QR khi có thể.
- **Dùng mật khẩu ví mạnh** và giữ thiết bị cùng ứng dụng ví của bạn luôn cập nhật.
- **Hãy nhớ ví là không lưu ký:** mạng lưới kiểm chứng rằng bạn đã ký một giao dịch, nhưng nó không bao giờ nắm giữ khoá của bạn. Các lựa chọn bảo mật của bạn là thứ bảo vệ bạn.

## Câu Hỏi Thường Gặp

**"Transaction timestamp is in the future" — điều đó nghĩa là gì?** Đồng hồ trên điện thoại hoặc máy tính của bạn bị sai. Mỗi giao dịch mang theo thời gian nó được ký, và mạng lưới chỉ chấp nhận các mốc thời gian gần với thời gian thực (đi trước tối đa một phút, cũ tối đa sáu giờ). Hãy bật ngày giờ tự động trên thiết bị của bạn và gửi lại. Sáu giờ chỉ là một biên an toàn cho một giao dịch phải chờ trong hàng đợi; một giao dịch bình thường được xác nhận trong vòng chưa đầy một phút.

**Nguồn cung coin có thực sự cố định không?**
Có. Nguồn cung tối đa là **100.000.000** coin, và không bao giờ có coin mới được đúc ra. Phần thưởng khối được trả từ một kho bạc đã được cấp vốn sẵn khi mạng lưới khởi động — chúng được *di chuyển*, không phải được tạo ra. Nên tổng lượng không bao giờ tăng.

**Mạng lưới có thể đóng băng hay tịch thu coin của tôi không?**
Không. Janzeer là không lưu ký: khoá của bạn chỉ sống trên thiết bị của bạn. Mạng lưới có thể kiểm chứng các giao dịch của bạn nhưng không thể di chuyển, đóng băng, hay lấy coin của bạn. Không có một bên trung tâm nào có quyền lực đó — và đó chính là lý do việc bảo vệ cụm từ khôi phục của chính bạn lại quan trọng đến vậy.

**Điều gì xảy ra nếu tôi làm mất cụm từ khôi phục?**
Nếu bạn vẫn còn ví đang mở và hoạt động trên thiết bị của mình, hãy khôi phục quyền truy cập trên một thiết bị mới bằng cách viết cụm từ ra ngay bây giờ trong khi bạn còn có thể. Nếu cụm từ bị mất *và* bạn mất quyền truy cập vào thiết bị, coin không thể được khôi phục bởi bất kỳ ai. Luôn giữ một bản sao lưu an toàn, ngoại tuyến của 12 từ.

**Validator là gì?**
Validator là một thành viên mà máy tính của họ giúp vận hành mạng lưới bằng cách luân phiên tạo khối. Bất kỳ ai cũng có thể trở thành một validator bằng cách chạy một node và đăng ký nó; không có bầu chọn hay phê duyệt. Validator tạo ra một khối sẽ giữ 100% phần thưởng của khối đó.

**Tôi có thể kiếm thu nhập bằng cách uỷ quyền hay staking coin của mình không?**
Không. Janzeer không có uỷ quyền, staking, hay bỏ phiếu. Không có cách nào để cho một validator vay coin của bạn để hưởng một phần phần thưởng của nó, và không có phần thưởng nào để "nhận (claim)". Cách duy nhất để kiếm phần thưởng của mạng lưới là tự vận hành một validator (xem "Vận Hành Validator"), việc này đòi hỏi một node và khoản đặt cọc không hoàn lại 2000.

**Bao lâu thì khoản thanh toán của tôi là cuối cùng?**
Janzeer có tính chung cuộc trong một khối. Một khi giao dịch của bạn được đưa vào một khối mà mạng lưới đồng thuận, nó là cuối cùng và không thể đảo ngược — không cần chờ thêm xác nhận.

**Tại sao tôi không thể đơn giản đặt lại mật khẩu nếu quên cụm từ?**
Mật khẩu của bạn chỉ mở khoá ví trên thiết bị nơi bạn đã đặt nó. Cụm từ khôi phục mới là chìa khoá chủ thực sự. Mật khẩu bị quên chỉ có thể xử lý được bằng cách khôi phục từ cụm từ trên một ví mới — nên cụm từ là thứ bạn không bao giờ được đánh mất.

**Tôi có thể tự tạo token của mình không?**
Chỉ khi bạn vận hành một validator. Tạo một token đòi hỏi bạn là một nhà vận hành node đã đăng ký, và tốn một khoản phí **5** coin. Nhưng bạn không cần là validator để *dùng* token — bất kỳ ai cũng có thể nhận và gửi token mà họ nắm giữ. Một token có nguồn cung riêng tách biệt và không bao giờ ảnh hưởng tới nguồn cung cố định của coin gốc.

**Chia sẻ địa chỉ của tôi có an toàn không?**
Có. Địa chỉ của bạn (`0x...`) chỉ cho phép người khác gửi coin cho bạn. Nó không bao giờ có thể được dùng để chi tiêu coin của bạn hay truy cập vào ví của bạn.

---

Trạng thái tài liệu: phiên bản 1.0. Hướng dẫn này phản ánh Janzeer node phiên bản 0.1.0. Các chi tiết chính xác ở mức byte và giao thức nằm trong Yellow Paper.
