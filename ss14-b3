/*
1. Xác định dữ liệu đầu vào đầu ra
	input: mã bệnh nhân, mã thuốc, số lượng cấp phát
    output: thông báo lỗi/thành công
2. Giải pháp
	áp dụng acid
		ATOMICITY (TÍNH NGUYÊN TỬ): Đảm bảo tất cả các thao tác bên trong một transaction được xem như một đơn vị đơn. Hoặc là tất cả các thao tác bên trong một transaction được thực hiện thành 
        công hoặc là sẽ không có một thao tác nào được thực thi cả.
        CONSISTENCY (TÍNH NHẤT QUÁN): Đảm bảo rằng CSDL thay đổi trạng thái chính xác khi một transaction được thực hiện thành công.
		ISOLATION (TÍNH ĐỘC LẬP): Cho phép các transaction hoạt động độc lập và minh bạch với nhau
		DURABILITY (TÍNH BỀN VỮNG): Đảm bảo rằng CSDL sẽ được hồi phục lại trạng thái chính xác nếu như các transaction thực thi thất bại.
*/
-- Triển khai mã nguồn theo các bước thực hiện
USE RikkeiClinicDB;

DELIMITER //
CREATE PROCEDURE sp_dispensing_medicine (IN in_patient_id INT, IN in_medicine_id INT, IN in_quantity INT, OUT out_error VARCHAR(100))
BEGIN
	DECLARE sp_stock int;
    DECLARE sp_price DECIMAL(10, 2);
    
	START TRANSACTION;
    SELECT stock, price INTO sp_stock, sp_price
    FROM Medicines
    WHERE medicine_id = in_medicine_id
    FOR UPDATE;
    
    IF sp_stock < in_quantity THEN
		ROLLBACK;
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = "Lỗi: Số lượng tồn kho không đủ";
	ELSE 
		UPDATE Medicines
        SET stock = stock - in_quantity
        WHERE medicine_id = in_medicine_id;
        
        UPDATE Patient_Invoices
        SET total_due = total_due + (in_quantity * sp_price), last_updated = NOW()
        WHERE patient_id = in_patient_id;
        
        COMMIT;
        SET out_error = 'Đã cấp phát thành công';
	 END IF;
END //
DELIMITER ;
-- kiểm thử sai
SET @msg = '';
CALL sp_dispensing_medicine(1, 2, 10, @msg);
SELECT @msg;
-- kiểm thử đúng
SET @msg = '';
CALL sp_dispensing_medicine(1, 1, 5, @msg);
SELECT @msg;