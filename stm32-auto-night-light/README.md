# 🌙 STM32 Automatic Night Light

Bu projede **STM32F103C8T6** kullanılarak ortam ışık seviyesi **ADC** üzerinden ölçülür.  
Karanlık olduğunda **LED otomatik yanar** ve **OLED ekranda hilal (moon)** ikonu görüntülenir.  
Aydınlık olduğunda **LED söner** ve ekranda **güneş (sun)** ikonu görünür.
Ayrıca ekranda **“Karanlık: X”** ve **doluluk barı** gösterilir.

Bu proje **sensör → karar → çıkış → görsel geri bildirim** mantığını gösteren temel bir otomasyon uygulamasıdır.

---

## 🛠 Kullanılan Donanım

| Bileşen | Açıklama |
|--------|----------|
| STM32F103C8T6 | Eğitim Kiti / BluePill |
| LDR + 10k Direnç | Işık sensörü (voltage divider) |
| SSD1306 OLED | 128x64 ekran, I2C iletişim |
| LED | Karanlıkta otomatik yanar |
| Buzzer (opsiyonel) | Projede pin tanımlı (aktif değil) |

---

## 🔌 Pin Bağlantıları

| Pin | Görev |
|-----|------|
| **PA2** | ADC1_IN2 → Işık sensörü okuma |
| **PA7** | LED çıkışı (RED_Pin) |
| **PA11** | Buzzer (isteğe bağlı) |
| **PB6** | I2C SCL (OLED) |
| **PB7** | I2C SDA (OLED) |

---

## 🧠 Çalışma Mantığı

1. Işık sensöründen ADC değeri okunur.
2. Sistem zaman içinde kendini **otomatik kalibre eder** (max değer takibi).
3. Işık seviyesi 0–100 arası normalize edilerek hesaplanır.
4. Eğer karanlık seviyesi **79'un üzerindeyse**:
   - LED **YANAR**
   - OLED → **Hilal ikonu**
5. Eğer karanlık seviyesi **79 veya altındaysa**:
   - LED **SÖNER**
   - OLED → **Güneş ikonu**

> Not: Sensörden okunan karanlık seviyesi dahili olarak **0–100** arası hesaplanır.  
> Ancak ekranda daha okunabilir olması için bu değer **1–10 arası** bir gösterim ölçeğine dönüştürülmüştür.  
> Yani 1 → çok aydınlık, 10 → çok karanlık olduğunu ifade eder.  
> LED kontrol eşiği ise **0–100 ölçeği** üzerinden yapılır (eşik: 79).


---

| Karanlık Değeri | LED | OLED İkonu | Açıklama |
|----------------|-----|------------|----------|
| > 79           | ✅ Açık | 🌙 Hilal   | Ortam karanlık |
| ≤ 79           | ⛔ Kapalı | ☀️ Güneş   | Ortam aydınlık |

---

## 📸 Çalışma Görselleri

### ☀️ Aydınlık Mod
![light](docs/light.jpg)

### 🌙 Karanlık Mod
![dark](docs/dark.jpg)

---
## 💻 Ana Kod Bölümü

```c
void ADC_Read(void)
{
    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, 10000);
    ADC_deger = HAL_ADC_GetValue(&hadc1);
    HAL_ADC_Stop(&hadc1);
}

while (1)
{
    ADC_Read();
    HAL_Delay(10);

    static uint32_t max_val = 1000;
    if (ADC_deger > max_val)
        max_val = ADC_deger;

    karanlik = (ADC_deger * 100) / max_val;
    if(karanlik < 10) karanlik = 10;

    if(karanlik > 79)
        HAL_GPIO_WritePin(RED_GPIO_Port, RED_Pin, GPIO_PIN_SET);
    else
        HAL_GPIO_WritePin(RED_GPIO_Port, RED_Pin, GPIO_PIN_RESET);

    ssd1306_Fill(Black);

    if(karanlik > 79)
        ssd1306_DrawBitmap(0, 28, icon_moon, 24, 24, White);
    else
        ssd1306_DrawBitmap(0, 32, icon_sun, 16, 16, White);

    ssd1306_SetCursor(0, 0);
    sprintf(buffer, "Karanlik: %lu", (uint32_t)karanlik);
    ssd1306_WriteString(buffer, Font_11x18, White);

    int barWidth = (karanlik * 128) / 100;

    ssd1306_DrawRectangle(0, 25, 128, 20, White);
    ssd1306_FillRectangle(0, 25, barWidth, 20, White);

    ssd1306_UpdateScreen();
}
