## Basic Instructions

* IP

        192.168.200.186

* Broker

        scumaker.org

* Port

        1883

* UserName

        empty

* Password

        empty

* ClientId

        WLED-03bc4a

* DeviceTopic

        wled/03bc4a

* GroupTopic

        wled/all


## Example

[python mqtt 极简例子](https://www.jianshu.com/p/0ed4e59b1e8f)

The server send mqtt messages to esp8266, and the basic framework is as follows:

```
import random
import time

from paho.mqtt import client as mqtt_client

broker = 'scumaker.org'
port = 1883
topic = "wled/03bc4a/api"
# generate client ID with pub prefix randomly
client_id = f'python-mqtt-{random.randint(0, 1000)}'


def connect_mqtt():
    def on_connect(client, userdata, flags, rc):
        if rc == 0:
            print("Connected to MQTT Broker!")
        else:
            print("Failed to connect, return code %d\n", rc)

    client = mqtt_client.Client(client_id)
    client.on_connect = on_connect
    client.connect(broker, port)
    return client


def publish(client):
    msg_count = 0

    msg = "WIN&T=1"
    result = client.publish(topic, msg)
    # result: [0, 1]
    status = result[0]
    if status == 0:
        print(f"Send `{msg}` to topic `{topic}`")
    else:
        print(f"Failed to send message to topic {topic}")


def run():
    client = connect_mqtt()
    client.loop_start()
    publish(client)


if __name__ == '__main__':
    run()

```

