# References 

## สารบัญ

* [print_topic_list](#print_topic_list)
* [addTopic](#addTopic)
* [wifi_begin](#wifi_begin)
* [mqtt_begin](#mqtt_begin)
  * [MQTT_CALLBACK_SIGNATURE](#MQTT_CALLBACK_SIGNATURE)
* [mqtt_reconnect](#mqtt_reconnect)
* [mqtt_connected](#mqtt_connected)
* [mqtt_loop](#mqtt_loop)
* [mqtt_publish](#mqtt_publish)

-------

### print_topic_list

```c++  
void print_topic_list() 
``` 
* แสดงชื่อของ topic ทั้งหมดทาง Serial 

```
0 : topic1
1 : topic2
2 : topic3 
```

### addTopic
```c++  
void addTopic(const char *topic) 
```

* เพิ่ม topic สำหรับ subscribe 

### wifi_begin

```c++  
wifi_begin(const char *ssid, const char *password) 
```

* เริ่มการเชื่อมต่อ กับ wifi โดยใช้ ssid และ password ที่กำหนด 
* มีการ restart บอร์ดเมื่อเชื่อมต่อไม่ได้ภายใน 2.5 วินาที

### mqtt_begin
```c++  
void mqtt_begin(const char *mqttServer, int mqttPort, MQTT_CALLBACK_SIGNATURE) 
```

* เริ่มการเชื่อมต่อ กับ mqtt server โดยใช้ที่อยู่ server และ port ตามที่กำหนด 
* ใส่ callback function ในรูปแปปตาม [MQTT_CALLBACK_SIGNATURE](#MQTT_CALLBACK_SIGNATURE)



### mqtt_reconnect
```c++  
void mqtt_reconnect() 
```

* เชื่อมต่อไปยัง mqtt server 
* กำหนดว่าจะทำการ subscribe topic ไหน
* เมื่อเชื่อมต่อเสร็จจะมีการส่งข้อความ "hello world" ไปใน topic ชื่อ outTopic 


### mqtt_connected
```c++   
boolean mqtt_connected() 
``` 

* ตรวจสอบสถานะการเชื่อมต่อกับ server
 
| สถานะ | ความหมาย |
|---------|------|
|   true       |   เชื่อมต่อกับ server    |
|    false      | ไม่เชื่อมต่อกับ server      |


### mqtt_loop
```c++  
void mqtt_loop() 
```
* ส่วนที่ถูกนำไปใช้งานใน ``` void loop ```
* เชื่อมต่อกับ server เพื่อคงการรับและส่งข้อมูล

### mqtt_publish
```c++  
void mqtt_publish(const char *topic, const char *payload) 
```

* ส่งข้อมูลในรูปแบบ string ไปยัง server และ topic ที่กำหนดไว้ 
* มีการตรวจสอบการเชื่อมต่อกับ server ก่อนส่งข้อมูล

---------
## เพิ่มเติ่ม

### MQTT_CALLBACK_SIGNATURE
```c++  
void callback(char *topic, byte *payload, unsigned int length) 
```

* ใช้เพื่อกำหนดว่าเมื่อได้รับข้อมูลจาก Topic ที่ Subscribe ไว้ให้ทำอะไรต่อ [ตัวอย่างการใช้งาน](#callback_example)

### callback_example
ตัวอย่างการใช้งาน เพื่อรับข้อความแล้วแสดงข้อความและ topic 
```c++ 
void callback(char *topic, byte *payload, unsigned int length)
{
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++)
  {
    Serial.print((char)payload[i]);
  }
  Serial.println();
}
```


