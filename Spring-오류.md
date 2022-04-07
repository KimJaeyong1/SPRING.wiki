<br>

# 1. log4j.dtd 지정된 파일을 찾을 수 없습니다.

+ 해결방법 1

    - log4j.dtd를 다운 받아 src\main\resources 경로에 넣는다.

    - download : https://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/xml/doc-files/

+ 해결방법 2
   - log4j.xml 수정하여 log4j.dtd의 경로를 직접 수정

    ```
    <!-- 수정 전 -->    
    <?xml version="1.0" encoding="UTF-8"?>    
    <!DOCTYPE log4j:configuration PUBLIC "-//APACHE//DTD LOG4J 1.2//EN" "log4j.dtd">    
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">    

    <!-- 수정 후 -->
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE log4j:configuration PUBLIC "-//APACHE//DTD LOG4J 1.2//EN" 
        "http://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/xml/doc-files/log4j.dtd">    
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
    ```

# 2. WARNING: An illegal reflective access operation has occurred
   테스트 중 다음과 같은 경고가 발생했다.

    WARNING: An illegal reflective access operation has occurred
    WARNING: Illegal reflective access by org.apache.ibatis.reflection.Reflector (file:/C:/Users/USER/.m2/repository/org/mybatis/mybatis/3.4.1/mybatis- 
    3.4.1.jar) to method java.lang.Object.finalize()
    WARNING: Please consider reporting this to the maintainers of org.apache.ibatis.reflection.Reflector
    WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
    WARNING: All illegal access operations will be denied in a future release

+ 해결방법 1
    - pom.xml mybatis 3.5.2 버전으로 수정 업그레이드 한 후 maven update 실행
