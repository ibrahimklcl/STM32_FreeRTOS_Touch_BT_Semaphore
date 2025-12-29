# STM32 FreeRTOS Touch Sensor & Bluetooth (Interrupt Deferral with Semaphores)

Bu proje, STM32 üzerinde FreeRTOS kullanarak **"Deferred Interrupt Processing" (Ertelenmiş Kesme İşleme)** tekniğini gösterir. Dokunmatik sensörden gelen kesmeler (Interrupts), Binary Semaphore kullanılarak güvenli bir şekilde Bluetooth görevine aktarılır.

## 🎯 Projenin Amacı
Gömülü sistemlerde Kesme Servis Rutinleri (ISR) mümkün olduğunca kısa tutulmalıdır. Bu projede, dokunma algılandığında ISR içinde UART işlemi yapmak yerine; işlem bir Semafor aracılığıyla bir RTOS görevine devredilmiş, böylece sistemin kilitlenmesi engellenmiştir.

## ⚙️ Çalışma Mantığı

1.  **Dokunma Algılama (ISR):** `TOUCH_PIN` (Rising Edge) tetiklendiğinde `HAL_GPIO_EXTI_Callback` çağrılır. Bu fonksiyon sadece `touchSemaphore`'u serbest bırakır (Release) ve çıkar. İşlem mikrosaniyeler sürer.
2.  **Bluetooth Görevi (Task):** `bluetoothTask` sürekli olarak semaforun gelmesini bekler (`osSemaphoreAcquire`).
3.  **Mesaj Gönderimi:** Semafor alındığında, görev uyanır ve UART üzerinden "DOKUNULDU!" mesajını gönderir. Bu sırada UART hattı `uartMutex` ile korunur.

## 🛠 Kullanılan RTOS Objeleri
* **osSemaphore (`touchSemaphore`):** Binary Semaphore. Kesme (ISR) ile Görev (Task) arasındaki senkronizasyonu sağlar.
* **osMutex (`uartMutex`):** UART hattını korumak için (Thread-Safety).
* **Tasks:**
    * `bluetoothTask`: Semaforu bekler ve veriyi gönderir.
    * `ledTask`: Sistemin çalıştığını gösteren Heartbeat LED'i.

## 🔌 Donanım
* **Giriş:** Kapasitif Dokunmatik Sensör (External Interrupt)
* **Çıkış:** HC-05/HC-06 Bluetooth Modülü (UART7)
* **MCU:** STM32 Serisi