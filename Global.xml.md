global.xml описывает общие свойства приложения

Тэг|Аттрибут|Назначение|Допустимые значения|
---|-----|----------|---------------|
rule|type|тип правила|всегда "global"|
rule|~~id~~|ID приложения|только латиница|
rule|mode|режим работы|OFF,ON,~~HIDE~~|
~~logo~~||имя иконки приложения|имя файла|
~~database~~||Вложенный элемент, допустим один элемент|XML структура|
~~>name~~||Не используется|любой текст, значение обязательно|
~~>driver~~||Драйвер используемой RDBMS|каноническое имя JDBC класса|
~~>url~~||URI к базе данных|URI|
~~>url>implementation~~||Вложенный элемент, описывающий альтренативные(оригинальные) реализации интерфейсов для работы с Базой данных. Допустим один элемент|XML структура|
~~>url>implementation>idatabasedeployer~~||Реализаций интерфейса IDatabaseDeployer|каноническое имя класса|

пример:
```xml
<?xml version="1.0" encoding="UTF-8"?><rule id="Staff" mode="on" type="global">
	<description>Структура</description>
	<logo>structure_small.png</logo>
	<database autodeploy="on">
		<name>Staff</name>
        <driver>org.postgresql.Driver</driver>
      <url>jdbc:postgresql://localhost:5433/jpatest</url> 
       <implementation>
			<idatabasedeployer>kz.lof.jpadatabase.DatabaseDeployer</idatabasedeployer>
			<idatabase>kz.lof.jpadatabase.Database</idatabase>
		</implementation>  
	<username>postgres</username>
		<password>smartdoc</password> <connectionid>lx4FpYR3teHRXIKnEuFi7Q==@@@SQV4B9aefv3RXIKnEuFi7Q==</connectionid></database>
	
	<entrypoint>Provider?type=static&amp;id=start</entrypoint>
    <defaultredirecturl>Provider?type=page&amp;id=structure_view</defaultredirecturl>
	<langs>
		<entry id="ENG" isprimary="1">English</entry>
		<entry id="RUS">Русский</entry>
		<entry id="KAZ">Казакша</entry>
		<!-- <entry id="CHO">中国</entry> -->
	</langs>
	<skins>
		<entry default="on" id="classic" path="./webapps/Staff/xsl">Classic</entry>
	</skins>
	<roles>
		<entry id="administrator"/>		
	</roles>
	<markdelaysec>5</markdelaysec>

	<eds mode="OFF">
		<keypass/>
		<keystore/>
	</eds>

</rule>
```