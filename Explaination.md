### Web Scraping
![Image](https://github.com/NgZhengYi/245278-STIW3054-A181-A1/blob/master/Images/Image%2003.PNG)
```html
<h2><span class="mw-headline" id="Trivia">Trivia</span></h2>

<table class="wikitable" border="1" cellpadding="2" cellspacing="0" 
style="font-size: 90%;">
<tbody><tr align="left">
<th>Ibu negara
</th>
<td><a href="/wiki/Kuala_Lumpur" title="Kuala Lumpur">Kuala Lumpur</a>
</td></tr>
<tr align="left">
<th>Pusat pentadbiran
</th>
```
Since there are no unique id for table and there are three table sharing class "wikitable"  
There are a traditional method which identify a nearest unique id
```java 
Element element = document.getElementById("Trivia")
```
```html
<span class="mw-headline" id="Trivia">Trivia</span>
```
By calling parent() of the Trivia which is "h2" and nextElementSibling() is the Trivia wikitable
```java
Element element = document.getElementById("Trivia").parent().nextElementSibling();
```
Selecting Table Rows
```java
Elements tableRows = element.select("tr");
```
By looping all the rows to get info  
Left Column Title "th" Right Column Value "td" and store it in arraylist
```java
for (int i = 0; i < tableRows.size(); i++) {
                //Table Rows size : 24
                String key = tableRows.get(i).select("th").text();
                String value = tableRows.get(i).select("td").text();
                //System.out.println("--------------- Record ---------------");
                //System.out.println((i+1) + ". " + key + " : " + value);
                triviaArrayList.add(new Trivia(key, value));
            }
```

***

### Write Excel
Define Workbook: By choosing XSSF format (xlsx) [[Info]](https://poi.apache.org/components/spreadsheet/)
Creating the Excel Sheet
```java
XSSFWorkbook workbook = new XSSFWorkbook();
Sheet sheet = workbook.createSheet("Trivia");
```
Styling your font and cell
Notice: Row cannot override Cell
```java
XSSFFont headerFont = workbook.createFont();
XSSFCellStyle headerXSSFCellStyle = workbook.createCellStyle();
```
Print Table from ArrayList   
Creating Row and set each Column (cell)   
```java
for (Trivia t : triviaArrayList) {
            Row row = sheet.createRow(count);
            row.createCell(1).setCellValue(t.getKey());
            row.createCell(2).setCellValue(t.getValue());
            count++;
}
```
Resize all column to make it fit the element
```java
for(int i = 0; i < columns.length; i++) {
            sheet.autoSizeColumn(i);
        }
```
Write into Excel File, by default it will store in your project file
```java
FileOutputStream fileOut = new FileOutputStream("Trivia.xlsx");
workbook.write(fileOut);
```
 
