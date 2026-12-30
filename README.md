<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# ID Card Recognition Server SDK for Linux and Docker (ID Document OCR)

This repository demonstrates the KBY-AI ID Card Recognition server SDK for Linux and Docker. It provides ID document OCR for ID cards, passports, and driver's licenses from more than 200 countries through a REST API.

## Quick Start

Pull and run the prebuilt Docker image:

```bash
sudo docker pull kbyai/idcard-recognition:latest
sudo docker run -e LICENSE="xxxxx" -p 8082:8080 -p 9002:9000 kbyai/idcard-recognition:latest
```

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/spaces/kby-ai/IDCardRecognition)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/idcard-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### ID Card Recognition SDK Features

  | Supported ID Type      | Functionalities | Release Type |
  |------------------|------------------|------------------|
  | ID Card        | Data Extraction (OCR)    | Android (Kotlin & Java) |
  | Passport        | Barcode Scanning    | iOS (Swift & Objective-C) |
  | Driver License        | MRZ Parsing    | Flutter (Dart) |
  |         | Auto-Capture    | Web Front-end (JavaScript) |
  |         | QR Code Scanning        | Server-Windows (Python) |
  |         | ID Documents from 200+ Countries        | Server-Linux (Python) |
  |         | 130+ Languages        |  |
  |         | ID Document Detection        |  |

### ID Card Recognition Repositories

  | No.      | Repository | Release Type |
  |------------------|------------------|------------------|
  | 1        | [ID Card Recognition - Android](https://github.com/kby-ai/IDCardRecognition-Android)    | Android |
  | 2        | [ID Card Recognition - iOS](https://github.com/kby-ai/IDCardRecognition-iOS)    | iOS |
  | 3        | [ID Card Recognition - Flutter](https://github.com/kby-ai/IDCardRecognition-Flutter)    | Flutter |
  | 4        | [ID Auto Capture - React](https://github.com/kby-ai/ID-document-capture-React)    | Web Front-end |
  | 5        | [ID Card Recognition - Windows](https://github.com/kby-ai/IDCardRecognition-Windows)        | Server-Windows |
  | ➡️        | <b>[ID Card Recognition - Linux](https://github.com/kby-ai/IDCardRecognition-Docker)</b>        | <b>Server-Linux</b> |
  | 7        | [ID Card Recognition - C#](https://github.com/kby-ai/IDCardRecognition-CSharp-.NET)        | Server-Windows |
  | 8        | [ID Card Liveness Detection - Linux](https://github.com/kby-ai/ID-Document-Liveness-Detection-Docker)        | Server-Linux |

## Try the API

### Online Demo

Test the SDK with your own images in the [KBY-AI online demo](https://web.kby-ai.com).
  ![ID card recognition server example](https://github.com/kby-ai/IDCardRecognition-Docker/assets/125717930/ff395174-d3e9-4198-bfc8-6024a8c31734)

## Documentation

See the [ID card SDK documentation](https://docs.kby-ai.com/help/product/id-card-sdk).

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to `http://18.221.33.238:8082/idcard_recognition`.
  - Base64-encoded image: send a `POST` request to `http://18.221.33.238:8082/idcard_recognition_base64`.

    Download the [Postman collection](https://github.com/kby-ai/IDCardRecognition-Docker/tree/main/postman/kby-ai-idcard.postman_collection.json) to get started quickly.

    ![ID card recognition server example](https://github.com/kby-ai/IDCardRecognition-Docker/assets/125717930/0ec93826-76d7-47a7-9065-6bd353bc79b3)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/IDCardRecognition-Docker/blob/9f8138fa83d39a80a95e71b52048dbfc6579558c/app.py#L14-L25

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 2 cores)
  - RAM: 4GB or more (Recommended: 8GB)
  - HDD: 4GB or more (Recommended: 8GB)
  - OS: Ubuntu 20.04 or later

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/IDCardRecognition-Docker.git
    ```
  - Download the [model files from Google Drive](https://drive.google.com/file/d/1fmTUG7a9IoMA8QiXR9A0xf3Cr6D5UkdC/view).
    ```bash
    cd IDCardRecognition-Docker
    
    wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1fmTUG7a9IoMA8QiXR9A0xf3Cr6D5UkdC' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=1fmTUG7a9IoMA8QiXR9A0xf3Cr6D5UkdC" -O data.zip && rm -rf /tmp/cookies.txt
    
    unzip data.zip
    ```
  - Build the Docker image:
    ```bash
    sudo docker build --pull --rm -f Dockerfile -t kby-ai-idcard:latest .
    ```
  - Run the Docker container:
    ```bash
    sudo docker run -v ./license.txt:/root/kby-ai-idcard/license.txt -p 8082:8080 -p 9002:9000 kby-ai-idcard:latest
    ```
  - Send us the machine code to receive your license key.

    Then replace the contents of `license.txt` with the license key you received, and run the Docker container again.

    ![ID card recognition server example](https://github.com/kby-ai/IDCardRecognition-Docker/assets/125717930/deab4a80-ae99-4646-a37d-b1441cff4dde)

    ![ID card recognition server example](https://github.com/kby-ai/IDCardRecognition-Docker/assets/125717930/7994cecd-05fb-42e7-a21d-986da0e2d796)

  - Test the API with Postman using these endpoints:

    Image file: send a `POST` request to `http://{xx.xx.xx.xx}:8082/idcard_recognition`.

    Base64-encoded image: send a `POST` request to `http://{xx.xx.xx.xx}:8082/idcard_recognition_base64`.

    Download the [Postman collection](https://github.com/kby-ai/IDCardRecognition-Docker/tree/main/postman/kby-ai-idcard.postman_collection.json) to get started quickly.

### 3. Run the Gradio Demo

  - Install Gradio
    Make sure the required dependencies are installed.

    Gradio requires Python 3.6 or later.

    Install Gradio with pip:
    ```bash
    pip install gradio
    ```
  - Run the demo:
    ```bash
    cd gradio
    python demo.py
    ```
  - Open the demo at `http://127.0.0.1:9000`.

## About SDK

### 1. Initializing the SDK

**Step 1**

  Get the machine code and use it to request a license.
  ```python
  machineCode = getMachineCode()
  print("machineCode: ", machineCode.decode('utf-8'))
  ```

**Step 2**

  Activate the SDK with the license you received.
  ```python
  setActivation(license.encode('utf-8'))
  ```  
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 3**

  After activation, initialize the SDK.
  ```python
  initSDK()
  ```
  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 2. APIs

  - ID Card Recognition

    A single function performs ID card recognition.

    Example:

    ```python
    ret = idcardRecognition(base64_image.encode('utf-8'))
    ```

    The function takes one parameter: the base64-encoded image (such as JPG or PNG).

    It returns the recognized information as a JSON string, or `NULL` if recognition fails.
