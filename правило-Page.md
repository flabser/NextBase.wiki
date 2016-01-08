правило Page описывает структуру будущего документа, который затем отобразится в браузере в виде HTML страницы после XSL преоброзования.

Тэг|Аттрибут|Назначение|Допустимые значения|
---|--------|----------|------------------|
rule|type|тип правила|всегда page|
rule|mode|режим работы|OFF,ON,~~HIDE~~|
rule|~~history~~|если включено записывет URL в историю в UserSession|OFF,ON|
description||Описание|хоть что|
caching||режим работы кеширования|[подробности...](https://github.com/flabser/NextBase/wiki/%D0%9A%D0%B5%D1%88%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-Page)|
xsltfile||указывается XSL- фаил для преоброзования|Если оставить пустым, то результирующий XML будет выведен без преоброзования. Если указать DEFAULT, сервер попытается найти по пути page/имя_правила.xls, если файл будет не найден в этом случае, то будет создан пустой фаил XSL-шаблон|
element|mode|||
element|type|||
element>name||||
element>value||||
element>events>doscipt||||
element>events>doscipt|source|||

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