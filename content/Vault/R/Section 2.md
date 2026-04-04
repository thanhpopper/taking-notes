modeest is package for mode estimation
``` 
library(modeest)
mlv(loan, method = "mfv")

```

## Estimate of the mode
```
mlv(x, method = "meanshift", par = mean(x))
```

mlv is a generic function for estimating the mode of a univariate distribution. Different estimates

prop.table(): create relative frequency table

## [[Ggplot2]]


To draw beautiful graphs, 
```
ggplot(df, aes(x = "", y = `Số lượng tài khoản quản lý`, fill = `Tên người quản lý`)) +
  geom_col(width = 1, color = "white") +
  coord_polar(theta = "y") +
  labs(title = "Tỷ trọng số tài khoản phụ trách của các quản lý") +
  theme_void() +
  scale_fill_manual(values = rainbow(nrow(df))) +
  geom_text(
    aes(label = label),
    position = position_stack(vjust = 0.5),
    size = 3
```

## TidyR

### pivot_wider

### data.frame
```
bang_tansuat <- data.frame(
  Dich_vu             = names(tab),
  Tan_suat            = as.integer(tab),
  Tan_suat_tuong_doi  = as.numeric(tab) / n,
  Tan_suat_phan_tram           = 100 * as.numeric(tab) / n,
  stringsAsFactors = FALSE
)
```
