# 🧩 StreamStore — Simple Kafka Streaming Demo

A minimal **Apache Kafka** example built with **Python** (using `kafka-python`) to demonstrate producer–consumer communication, message streaming, and graceful shutdown handling with `KeyboardInterrupt`.

---

## ⚙️ Features

✅ Single **Kafka broker** (KRaft mode – no Zookeeper)  
✅ **Producer** sends JSON messages at intervals  
✅ **Consumer** reads messages and commits offsets manually  
✅ Clean exit using `KeyboardInterrupt` (Ctrl + C)  
✅ Simple logging, retry, and error handling  
✅ Ready to expand for stream pipelines or analytics

---

## 🏗️ Project Structure