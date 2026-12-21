# Rekia Fadla

Computer systems engineering student at ESI-SBA. I build small systems end to end: sensor, model, interface. I also design the interface.

Looking for a **research internship** in embedded systems, edge AI or applied machine learning, starting early 2027.

[Portfolio](https://rekia-fadla.netlify.app/) · [LinkedIn](https://linkedin.com/in/fadla-rekia-375060336) · [Behance](https://www.behance.net/fadlarekia) · [r.fadla@esi-sba.dz](mailto:r.fadla@esi-sba.dz)

<!--
Optional banner, once you have designed one in Figma (1280 x 320 px, upload to assets/banner.png):
<img src="assets/banner.png" alt="Rekia Fadla" width="100%">
-->

## Selected work

<table>
  <tr>
    <td width="340" valign="middle">
      <a href="https://github.com/roukaiafadla/fake-news-ctthro-koa"><img src="assets/fake-news.png" width="320" alt="Test F1 by method"></a>
    </td>
    <td valign="middle">
      <h4><a href="https://github.com/roukaiafadla/fake-news-ctthro-koa">Fake news detection with game-based metaheuristics</a></h4>
      Tuned SVM and XGBoost with two recent metaheuristics on the multimodal FineFake dataset: 30 paired runs per method, with proper statistics. The search won on validation but not on the test set, and an untuned SVM was the best model (macro-F1 0.781). The data also contains a platform shortcut worth 73.1 % accuracy.
      <br><br>
      <sub>Python · scikit-learn · XGBoost · NumPy · CLIP</sub>
    </td>
  </tr>
  <tr>
    <td width="340" valign="middle">
      <a href="https://github.com/roukaiafadla/smart-parking"><img src="assets/smart-parking.jpg" width="320" alt="Smart Parking prototype"></a>
    </td>
    <td valign="middle">
      <h4><a href="https://github.com/roukaiafadla/smart-parking">Smart Parking</a></h4>
      The barrier opens only if the RFID badge and the license plate (YOLOv12 + EasyOCR) both match. Fail-safe exit, MQ-2 fire detection with email alerts, Flask and MongoDB admin dashboard. I led hardware integration and plate recognition. Team of 4.
      <br><br>
      <sub>Raspberry Pi · Arduino · Flask · MongoDB · OpenCV</sub>
    </td>
  </tr>
  <tr>
    <td width="340" valign="middle">
      <a href="https://github.com/roukaiafadla/plantcare"><img src="assets/plantcare.jpg" width="320" alt="PlantCare prototype"></a>
    </td>
    <td valign="middle">
      <h4><a href="https://github.com/roukaiafadla/plantcare">PlantCare</a></h4>
      ESP32 sensing, MQTT, a Node.js and MongoDB backend and a live WebSocket dashboard. The watering decision runs on the ESP32, so the pump works even if the backend is down. Solo project.
      <br><br>
      <sub>ESP32 · MQTT · Node.js · WebSocket · MongoDB</sub>
    </td>
  </tr>
  <tr>
    <td width="340" valign="middle">
      <a href="https://github.com/roukaiafadla/iot-intrusion-detection-ml"><img src="assets/intrusion.png" width="320" alt="Test F1 of the four models in the Shiny app"></a>
    </td>
    <td valign="middle">
      <h4><a href="https://github.com/roukaiafadla/iot-intrusion-detection-ml">Intrusion detection in network traffic</a></h4>
      KNN and a decision tree on UNSW-NB15, K-means and DBSCAN on N-BaIoT, deployed in an R Shiny app. Removing the 41 % of rows that were duplicates or conflicting changed the problem; preprocessing mattered more than the algorithm. Team of 3.
      <br><br>
      <sub>R · caret · rpart · dbscan · Shiny</sub>
    </td>
  </tr>
  <tr>
    <td width="340" valign="middle">
      <a href="https://github.com/roukaiafadla/tinyml-env-anomaly"><img src="assets/tinyml.jpg" width="320" alt="TinyML prototype"></a>
    </td>
    <td valign="middle">
      <h4><a href="https://github.com/roukaiafadla/tinyml-env-anomaly">TinyML anomaly detection on ESP32</a></h4>
      Unsupervised autoencoder (101 parameters, 3.4 KB after INT8 conversion) for indoor temperature, humidity and motion, with a checksummed flash logger. Training and conversion are done; on-device inference and labeled evaluation are next.
      <br><br>
      <sub>ESP32 · C++ · Python · TensorFlow Lite</sub>
    </td>
  </tr>
</table>

## Design

UI/UX, brand and graphic design. Full case studies on [Behance](https://www.behance.net/fadlarekia).

<!--
Add 3 design thumbnails here once you have them (same size):
<table>
  <tr>
    <td><a href="https://www.behance.net/fadlarekia"><img src="assets/design-1.png" width="320" alt="Waraq"></a></td>
    <td><a href="https://www.behance.net/fadlarekia"><img src="assets/design-2.png" width="320" alt=""></a></td>
    <td><a href="https://www.behance.net/fadlarekia"><img src="assets/design-3.png" width="320" alt=""></a></td>
  </tr>
</table>
-->

## Tools

- **Embedded:** ESP32, Arduino, Raspberry Pi, C/C++, MQTT, TensorFlow Lite
- **ML:** Python, NumPy, scikit-learn, XGBoost, TensorFlow, OpenCV, R
- **Web:** Node.js, Express, Flask, React, MongoDB
- **Design:** Figma, Photoshop, Illustrator
