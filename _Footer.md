셔야 할 위치와 폴링/인터럽트 방식의 코드를 순서대로 안내해 드립니다.

1. 공통 사전 설정 (main.c 파일)
문자열 처리를 위해 main.c 파일 위쪽에 있는 Includes 영역과 변수를 선언하는 PV 영역에 코드를 추가합니다.

위치: main.c 파일의 상단

C
/* USER CODE BEGIN Includes */
#include <stdio.h>
#include <string.h>
/* USER CODE END Includes */
위치: main.c 파일의 전역 변수 선언부

C
/* USER CODE BEGIN PV */
int counter = 0;
char uart_buf[30];
/* USER CODE END PV */
2. 첫 번째 방식: 폴링 (Polling) 방식 코드
폴링 방식은 데이터 전송이 완료될 때까지 CPU가 대기하는 HAL_UART_Transmit() 함수를 사용합니다. main.c 파일 안의 main() 함수 내부에 있는 while (1) 루프 안에 아래 코드를 넣으시면 됩니다.

위치: main.c 파일 내부 while (1) 루프 안

C
  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
      memset(uart_buf, 0, sizeof(uart_buf)); // 버퍼 초기화
      sprintf(uart_buf, "Counter: %d\r\n", counter); // 문자열 포맷팅
      
      // 폴링 방식으로 UART 송신 (마지막 100은 Timeout 타임아웃 값입니다)
      HAL_UART_Transmit(&huart3, (uint8_t*)uart_buf, strlen(uart_buf), 100); 
      
      counter++;       // 카운터 1 증가
      HAL_Delay(1000); // 1초(1000ms) 대기
      
    /* USER CODE END WHILE */
3. 두 번째 방식: 인터럽트 (Interrupt) 방식 코드
인터럽트 방식은 데이터 전송을 하드웨어에 맡기고 CPU는 바로 다음 코드를 실행하는 HAL_UART_Transmit_IT() 함수를 사용합니다. 강의 자료(image_a40f8e.jpg)에 제시된 예시 코드가 바로 이 방식입니다.

위치: main.c 파일 내부 while (1) 루프 안 (폴링 방식 코드를 지우고 아래 코드로 교체하세요)

C