1. lambda 는 함수를 한 줄에 만들 수 있는 함수
	lambda(매개변수: 함수 식)
	ex) lambda(x,y: x+y)(10,20)
	     ->30

2.filter는 리스트에 들어있는 원소들을 함수에 적용시켜서 참인 값들로 새로운 리스트
	list(filter(lambda x: x < 5, range(10))) # 파이썬 2 및 파이썬 3
	[0, 1, 2, 3, 4]

3. 리스트에서 중복되는 원소 있을 때 index 여러개 찾기
	rest_list = list(filter(lambda x:test_list[x]==값, range(len(test_list_))))

4. python *args / **kwargs
	*args -> *a, *b... 이름은 상관없음, 여러개 인자 받을때 사용
	ex) 사람 이름을 받아서 성과 이름을 분리하고 싶은데 몇개 입력할지를 모름.
	튜플 형태로 출력됨

	**kwargs -> 키워드==특정 값 형태로 함수 호출 가능. 딕셔너리