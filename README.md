# BOTAŞ Warehouse Stock Tracking: Mobile App

Flutter app that replaced paper-based warehouse tracking at BOTAŞ. Staff log in, photograph items with the camera or pick a photo from the gallery, and an object detection model recognizes the items so stock counts can be updated from the phone. Built during my software engineering internship at BOTAŞ (July to August 2023), together with the [detection server](https://github.com/ferhanburak/BotasProje_WebServer).

*Türkçe: BOTAŞ stajımda geliştirdiğim, kâğıt tabanlı depo takibinin yerini alan Flutter uygulaması. Ürün fotoğrafı yapay zekâ ile tanınıyor, stok adetleri telefondan güncelleniyor.*

## Features

- **Login** with Firebase Authentication (email and password).
- **Product list** from Cloud Firestore showing each item and its count, updated live.
- **Update stock**: edit an item's count from the list.
- **Recognize items from a photo**: take a picture or choose one from the gallery; the image is compressed, sent as base64 to the Python server, and a YOLOv4-tiny model returns the detected items.
- Firestore's local cache lets entries be made with a weak connection and synced afterwards.

## Architecture

```
Flutter app
 ├─ Firebase Auth          login
 ├─ Cloud Firestore        products: productName, productCount
 └─ HTTP POST /web  ─────▶ Python server (Bottle + OpenCV DNN + YOLOv4-tiny)
```

## Model

YOLOv4-tiny trained on warehouse item photos I took myself plus images from public sources. YOLOv8 was also trained and compared on the same task; YOLOv4-tiny gave better results and was used. Details are in the [server repo](https://github.com/ferhanburak/BotasProje_WebServer).

## Tech

Flutter (Dart) · Firebase Auth · Cloud Firestore · image_picker · flutter_image_compress · http

## Project structure

```
mobil_app-main/lib/
├─ main.dart
├─ screens/
│  ├─ loginScreen.dart          login
│  ├─ products.dart             product list and stock updates
│  ├─ checkImageScreen.dart     camera or gallery choice
│  └─ GallerySelectScreen.dart  image selection and sending
├─ services/                    authentication and HTTP calls
├─ DatabaseManager/
└─ Widgets/
```

## Running

```bash
cd mobil_app-main
flutter pub get
flutter run
```

Requires a Firebase project and the detection server running at the address set in `lib/services/HttpService.dart`.
