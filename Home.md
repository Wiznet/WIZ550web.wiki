Welcome to the WIZ550web wiki!

## Future Plan

WIZ550web에 (혹은 WIZnet products 중 웹 서버 기능을 제공하는 경우) 필요하거나 고객의 요구가 있을 가능성이 있는 구성 요소를 업데이트 바랍니다.

* Web server (Firmware code)
 * File System for flash memory / Dataflash APIs (Web content storage)
 * FTP Server (for web content storage access)
   * Under development (James - Jim)
 * DDNS Client

* Web page (HTML / JavaScript + Firmware code)
 * File upload function example (multipart / form-data Post, e.g., App firmware update)
 * Login function example
 * Mobile web application example

* Security
 * HTTPS (HTTP over SSL) support
   * need extra SSL/TLS library


* ETC
 * IFTTT service (Event trigger, 웹 페이지를 통한 설정) 
 * 웹 페이지의 간단한 설정을 통해 Xively 등 Cloud server 연동 기능 
   * 데이터 수집 / 모니터링 목적, 별도의 logging 및 저장이 어려운 임베디드 웹 서버 장치에 필요한 요소
 * CIFS/SMB (Windows) or NFS (Linux); 네트워크 스토리지
