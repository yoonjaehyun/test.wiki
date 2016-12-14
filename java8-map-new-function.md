    Map<String, Integer> mmm = new HashMap<>();
    //이전값과 새값을 이용해서 계산된 값으로 put or update, 이놈이 제일 유용해 보입니다.
    mmm.merge("a", 1, (old/* null */, curVal/* 1 */) -> old + curVal );
    mmm.merge("a", 5, (old/* 1 */, curVal/* 5 */) -> old + curVal );
    mmm.merge("b", 3, (old/* null */, curVal/* 3 */) -> old + curVal );
    System.out.println(mmm);  // {a=6, b=3}


    //기존값 있으면 보호, 없으면 put
    mmm.computeIfAbsent("a", key -> 999);
    System.out.println(mmm); //{a=6, b=3}
    mmm.computeIfAbsent("c", key -> 999);
    System.out.println(mmm); //{a=6, b=3, c=999}

    //기존값이 있을때만 modify
    mmm.computeIfPresent("c", (k, v)-> v + k.length());
    mmm.computeIfPresent("d", (k, v)-> v+10); // key d는 없어서 무시됨
    System.out.println(mmm); //{a=6, b=3, c=1000}


    //이전값이 있을경우 연산, 없을경우 put
    mmm.compute("a", (k /* "a" */, v/*old value : 6*/) -> v*10);
    //기존값이 null일 경우 exception이 발생하기 때문에 방어로직을 넣어야 함
    mmm.compute("d", (k, v/*old value : 6*/) -> v==null?1:v*10);
    System.out.println(mmm); //{a=60, b=3, c=1000, d=1}