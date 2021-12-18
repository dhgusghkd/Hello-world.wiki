Welcome to the Hello-world wiki!
## 제목 
여기는 본문

* 여기는 리스트
> 여기는 인용문


```
public class Ex01 {
	public static void main(String[] args) {
		int input;
		
		System.out.println("숫자를 입력하세요");
		Scanner scanner = new Scanner(System.in);
		String a = scanner.nextLine();
		
		input = Integer.parseInt(a);
		
		if(input == 0 ) {
			System.out.println("0이아닙니다.");
		} else {
			System.out.printf("%d 입니다.",input);
		}
```