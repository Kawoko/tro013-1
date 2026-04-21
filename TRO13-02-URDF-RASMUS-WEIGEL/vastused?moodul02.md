# Moodul 02 – URDF analüüs ja visualiseerimine

## Ülesanne 1

1. Lüle (linke) on:
- base_footprint
- base_link
- front_left_wheel_link
- front_right_wheel_link
- rear_left_wheel_link
- rear_right_wheel_link
- laser_link
- camera_link
- camera_optical_link
- imu_link
- sonar_link

Kokku: 11 linki

2. Liigeseid (joint) on:
- base_footprint_joint
- front_left_wheel_joint
- front_right_wheel_joint
- rear_left_wheel_joint
- rear_right_wheel_joint
- laser_joint
- camera_joint
- camera_optical_joint
- imu_joint
- sonar_joint

Kokku: 10 jointi

3. Rataste liigesed on tüüpi `continuous`, sest rattad peavad pöörlema piiramatult ja neil ei ole kindlaid min/max nurki.

4. `visual` määrab, kuidas robot või selle osa välja näeb RViz2-s ja visualiseerimisel. `collision` määrab füüsilise kuju kokkupõrgete arvutamiseks. Collision kuju võib olla lihtsam kui visual kuju.

5. `base_footprint` on maapinnal asuv roboti tugiraam, `base_link` on roboti keha põhiline koordinaatraam kere kõrgusel. See eristus on vajalik navigatsiooni ja TF süsteemi jaoks.

---

## Ülesanne 3

1. PROTO faili roll Webotsis on kirjeldada roboti välimust ja füüsikalist käitumist simulatsioonis.

2. URDF annab Webotsi ja ROS2 kontekstis infot roboti linkide, jointide, TF puu, andurite asukohtade ja ROS2 sidumise kohta.

3. Kui sooviksin muuta roboti välimust Webots simulatsioonis, muudaksin PROTO faili, sest see kontrollib simulatsiooni visuaali ja füüsikat. URDF on rohkem ROS2 struktuuri ja TF jaoks.

---

## Mudeli muutmine

Lisasin roboti ette ultrahelianduri `sonar_link`, mis on kinnitatud `base_link` külge `fixed` tüüpi liigesega `sonar_joint`.