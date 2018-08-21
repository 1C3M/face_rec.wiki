# API
* recognize.py
    * main의 read_files_in_dir의 위치를 읽을 npy있는 디렉토리로 변경
    * std input으로 비교할 npy의 디렉토리및 이름을 주면, 매칭된 이름 및 distance나옴

* encoding_and_send.py
    * 약 3초 간격으로 찍고, 인코딩해서 보내는 역할
    * while loop안에 URL 주소로 보내는 줄 추가해야됨