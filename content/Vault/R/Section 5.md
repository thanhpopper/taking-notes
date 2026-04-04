[[Time series]]

### 1. Library
-  forecast
-  lubridate
-  tsibble
-  fable

### 2. Usage

#### 2.1. tsibble
vignette: 

```
interest_rate <- interest_rate %>% 
  mutate(month = yearmonth(month)) %>% 
  as_tsibble(index = month)
```

