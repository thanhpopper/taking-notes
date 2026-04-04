# Yêu cầu 3 - PivotTable: tóm tắt số khách hàng theo giới tính × kỳ hạn gửi tiền
```
bang_thong_ke <- table(TienGuiKhachHang$`Giới tính`, TienGuiKhachHang$`Kỳ hạn`)
addmargins(bang_thong_ke)
```

