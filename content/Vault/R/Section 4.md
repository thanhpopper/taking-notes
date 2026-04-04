Linear regression in R
```
# Tinh he so xac dinh
# Du bao gia tri va phan du:
fitted1 <- model1$fitted.values
resid1 <- model1$residuals
# Tinh SST (Tong binh phuong toan phan):
SST <- sum((credit$Charges - mean(credit$Charges))^2)
# Tinh SSR (Tong binh phuong hoi quy)
SSR <- sum((fitted1 - mean(credit$Charges))^2)
# Tinh SSE (Tong binh phuong do sai so):
SSE1 <- sum((credit$Charges - fitted1)^2)
# Tinh he so xac dinh (R)
R_squared1 <- SSR / SST
```

