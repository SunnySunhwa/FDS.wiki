# NETWORK
## TCP/IP 계층모델

1. Newtwork Interface
	- Hardware - Lan 카드
		(Network Interface Card, 네트워크 어댑터)
	- Ethernet (선꼽는것)
	- ADSL
2. Internet
	- 목적IP까지 data를 전송
3. Transport
	- 목적지 프로세스: 실행되고 있는 프로그램에 전송
	- TCP - UDP
4. Application
	- 눈에 보이게 유저에게 서비스를 제공
---

## ARP (Address Resolution Protocol)
: IP address(추상적) -> Mac address(기기주소) 전환하는 것.
- 상대의 맥주소를 알고 있어야 데이터 전송이 가능.
- 브로드캐스트를 통해 본인 IP가 아닌 컴퓨터는 무시하고,
	해당하는 IP가 본인의 맥주소를 라우터를 통해 요청한 컴퓨터에 전송.




*Q. 그럼 왜 맥주소만 쓰지 않을까?* . 

IP: 최종 목적지의 주소  
Mac address: 근처에 있는 하드웨어의 주소 (최종목적지 다음에 보낼)  
따라서, 한번 생긴 맥주소는 한번 쓰고 버림.

