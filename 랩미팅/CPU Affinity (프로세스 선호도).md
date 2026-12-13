특정 process나 thread 가 실행될 수 있는 CPU Core 범위를 지정하거나 고정하는 OS 기능. 
*Affinity: 애착, 경향성 ...*

- 평상시: OS scheduler 가 알아서 process 를 여러 core에 자유롭게 분산, 이동, 실행
- CPU Affinity 적용시: 특정 process 가 지정한 core 에서만 실행되도록 제한
- Core pinning: 하나의 특정 core에서만 process 완전히 고정하는 것

장점
- Cache affinity (캐시 친화성): cache hit rate 향상
- latency 감소: 코어 간 이동비용, 응답시간의 변동 줄어듬
- NUMA 최적화: 멀티소켓 서버 환경에서 process, 특정 소켓의 코어에 고정해 느린 원격 메모리 접근 방지 
	*원격 메모리 접근: 멀티소켓 서버에서 각 cpu 소켓이 다른 소켓의 메모리에 접근하는 경우*

https://developer0hye.tistory.com/931
