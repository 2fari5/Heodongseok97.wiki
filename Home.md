------------------
오픈소스활용 프로젝트

## 제목 : Eating Game

## 커밋시기 및 변경 사항

## 6월 5일 : Commit
            배경음악 추가 
            게임 플레이 방식 대폭 변경, 플레이어 아이콘 변경
            배경사진 추가, 조작법 변경, 플레이어 속도 변경

## 6월 6일 : Commit and Merge
           아이템1 추가
           기존에 했던 오류 수정, 플레이어 시작 위치 수정
           스코어 추가
           병합
           플레이어 시작위치, 점수판 위치 변경
           아이템 먹는 효과 추가
           게임 중지 버튼, 중지 화면 추가

## 6월 7일 : Commit
            아이템2 추가

## 6월 8일 : Commit and Merge
          배경음악 소리 조절
          초기화면 + 버튼 클릭시 실행기능 추가
          병합2
          아이템2 먹는 효과, 먹을때 스코어 점수+ 기능 추가
          플레이어, 아이템 아이콘 변경 및 아이템 획득 시 효과음 추가
          초기화면 배경 추가 , 아이템 이동반경 확장
          아이템2 획득 시 효과음 추가, 배경음악 변경
          최종 병합


 > 인용한 소스코드 
 ```
public void playSound(String pathName, boolean isLoop) {
		try {
			clip = AudioSystem.getClip();
			File audioFile = new File(pathName);
			AudioInputStream audioStream = AudioSystem.getAudioInputStream(audioFile);
			clip.open(audioStream);
			clip.start();
			if (isLoop)
				clip.loop(Clip.LOOP_CONTINUOUSLY);
		} catch (LineUnavailableException e) {
			e.printStackTrace();
		} catch (UnsupportedAudioFileException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
```	