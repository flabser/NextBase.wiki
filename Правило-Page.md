правило Page описывает структуру будущего документа, который затем отобразится в браузере в виде HTML страницы после XSL преоброзования.

Тэг|Аттрибут|Назначение|Допустимые значения|
---|-----|----------|---------------|
rule|type|тип правила|всегда "page"|
rule|~~id~~|ID правила|если оставить пустым то идентификатором будет считатся имя файла правила без расширения|
rule|mode|режим работы|OFF,ON,~~HIDE~~|
rule|~~history~~|если включено записывет URL в историю в UserSession|OFF,ON|
description||Описание|любое|
caching||режим работы кеширования|[подробности...](https://github.com/flabser/NextBase/wiki/%D0%9A%D0%B5%D1%88%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-Page)|
xsltfile||указывается XSL- фаил для преобразования|Если оставить пустым, то результирующий XML будет выведен без преобразования. Если указать DEFAULT, сервер попытается найти XSL по пути *page/имя_правила.xls*, если файл будет не найден то в этом случае будет создан пустой фаил XSL-заготовка|
element||Вложенный элемент, допустимо несколько элементов|XML структура|
element|mode|Режим работы вложенного элемента|OFF,ON,~~HIDE~~|
element|type|Тип вложенного элемента|~~STATIC_TAG~~,SCRIPT,INCLUDED_PAGE,~~QUERY~~|
element>name||ID вложенного тега. Используется для указания корневого тега для результата вложенного элемента|Любое значение или допустимо не указывать, в этом случае тег будет отсутствовать|
element>value||Указывается имя правила при type=INCLUDED_PAGE|ID вложенного правила|
element>events>doscipt||Указывается скрипт при type=SCRIPT_PAGE|Каноническое имя класса скрипта|
element>events>doscipt|source|тип скрипта|~~FILE~~, GROOVY_FILE, JAVA_CLASS. При указании GROOVY сервeр сам способен  откомпилиповать исходный (*.groovy )файл и запустить, в случае JAVA файл должен быть откомпилирован заранее|

пример:
```xml
<?xml version="1.0" encoding="utf-8"?>
<rule type="page" mode="on" history="on">
	<description></description>
	<caching>NO_CACHING</caching>
	<xsltfile>DEFAULT</xsltfile>
	<element mode="ON" type="INCLUDED_PAGE">
		<name>outline</name>
		<value>outline</value>
	</element>
	<element mode="ON" type="SCRIPT">
		<name>view_content</name>
		<events>
			<doscript source="JAVA_CLASS">municipalproperty.page.view.AutomobileView</doscript>
		</events>
	</element>
	 <element mode="ON" type="INCLUDED_PAGE">
		<name>share_view_captions</name>
		<value>share_view_captions</value>
	</element>
	
</rule>
```