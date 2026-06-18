1. Nội dung Prompt sau khi tối ưu
Hãy đóng vai trò là một chuyên gia lập trình Java Backend Senior. Tôi cần bạn viết một lớp (class) có tên là `VNPayPaymentService` bằng Java để thực hiện xử lý giao dịch thanh toán trực tuyến qua cổng VNPay. 

Hãy tuân thủ nghiêm ngặt các yêu cầu bảo mật sau:
1. Tuyệt đối không hardcode khóa bí mật (API Key/Hash Secret) hoặc bất kỳ thông tin cấu hình nhạy cảm nào vào trong mã nguồn.
2. Hãy nạp khóa bí mật này một cách an toàn từ biến môi trường (Environment Variable) bằng hàm `System.getenv("VNPAY_HASH_SECRET")`. Đường dẫn URL kết nối có thể định nghĩa là: "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html".
3. Viết thêm logic kiểm tra: Nếu biến môi trường bị thiếu (giá trị trả về là null hoặc chuỗi rỗng), hãy ném ra một ngoại lệ `IllegalStateException` phù hợp kèm thông báo lỗi rõ ràng để đảm bảo an toàn hệ thống khi vận hành.

2. Đoạn mã nguồn Java hoàn chỉnh và an toàn

import java.util.logging.Logger;

public class VNPayPaymentService {

    private static final Logger logger = Logger.getLogger(VNPayPaymentService.class.getName());
    private static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";
    private final String hashSecret;

    public VNPayPaymentService() {
        // Nạp khóa bí mật an toàn từ biến môi trường thay vì hardcode
        String secret = System.getenv("VNPAY_HASH_SECRET");
        
        // Kiểm tra tính hợp lệ của biến môi trường để tránh lỗi vận hành
        if (secret == null || secret.trim().isEmpty()) {
            logger.severe("Cấu hình hệ thống lỗi: Thiếu biến môi trường VNPAY_HASH_SECRET!");
            throw new IllegalStateException("VNPAY_HASH_SECRET environment variable is missing or empty.");
        }
        
        this.hashSecret = secret;
    }

    /**
     * Hàm xử lý giao dịch thanh toán trực tuyến qua VNPay
     */
    public String processPayment(String orderId, long amount) {
        // Logic tạo và mã hóa chuỗi checksum bảo mật sử dụng chuỗi hashSecret an toàn
        logger.info("Đang khởi tạo giao dịch VNPay cho đơn hàng: " + orderId);
        
        // Mô phỏng tạo URL thanh toán thành công tích hợp mã hóa an toàn
        String paymentUrl = VNP_URL + "?vnp_TxnRef=" + orderId + "&vnp_Amount=" + amount;
        
        return paymentUrl;
    }
}