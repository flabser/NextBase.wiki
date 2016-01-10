global.xml описывает общие свойства приложения

Тэг|Аттрибут|Назначение|Допустимые значения|
---|-----|----------|---------------|
rule|type|тип правила|всегда "global"|
rule|~~id~~|ID приложения. Значение иногда перекрывается названием корневой директории правила :beetle: |только латиница|
rule|mode|режим работы|OFF,ON,~~HIDE~~|
~~appname~~||Имя приложения (не используется)|любое значение|
~~logo~~||имя иконки приложения|имя файла|
~~database~~||Набор свойств Базы Данных (далее БД)|XML структура|
~~database~~|~~autdeploy~~|При запуске серевер будет проверять созданы ли стандартные таблицы в базе, если нет то таблицы создаются. Если таблицы созданы то допустимо отключить, при этом повысится скорость загрузки серевера|"ON" или любое значение|
~~name~~||Не используется|любой текст, значение обязательно|
~~driver~~||Драйвер используемой RDBMS|каноническое имя JDBC класса|
~~url~~||URI к базе данных|URI|
~~implementation~~||Вложенный элемент, описывающий альтернативные(оригинальные) реализации интерфейсов для работы с БД|XML структура|
~~idatabasedeployer~~||Реализация интерфейса IDatabaseDeployer|Каноническое имя класса|
~~idatabase~~||Реализация интерфейса IDatabase|Каноническое имя класса|
~~username~~||Имя пользователя БД. После первой авторизации сервер удалит это значение, предварительно зашифровав его|Зарегестрированное имя пользователя в БД|
~~password~~||Пароль пользователя БД. После первой авторизации сервер удалит это значение, предварительно зашифровав его|Пароль пользователя в БД|
~~connectionid~~||Тег создается серевером и содержит хеш строку для авторизации серевра в БД|Устанавливает серевер|
~~entrypoint~~||URL по умолчанию (не используется)|URL|
defaultredirecturl||URL по умолчанию для redirect после авторизации|URL|
langs||Набор свойств локализации|XML структура|
entry|id|||
entry|isprimary|||
~~skins~~||Набор свойств оформлении|XML структура|
entry|~~id~~|||
entry|~~default~~|||
entry|~~path~~|||
~~roles~~||Описание используемых ролей в приложении|XML структура|
entry|~~id~~|||
markdelaysec||Время для отметки "прочтен"|число секунд|
~~daemons~~||Набор свойств связанных с запуском некоторых фоновых процессов по расписанию (в основном использумых в приложении Workflow)|XML фрагмент для указания расписания. Если не указать , то данные процессы буду запускаться в любом случае, по расписанию по умолчанию|
eds||Описание свойств электронной подписи||
eds|mode|режим работы|OFF,ON,~~HIDE~~|
keypass||||
keystore||||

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