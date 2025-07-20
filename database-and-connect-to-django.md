download mysql 

creat a schima


learning CRUD operations (creat,read,update,delete)


creat command is > INSERT INTO DBname.tablename (column1name,column2name,….) VALUES (value1,value2,….)


read command id > SELECT * FROM <TableName> update command is > UPDATE <TableName> SET Column1=Value1, Column2=Value2,…, WHERE id=exaple1


delete command is> DELETE FROM <TableName> WHERE <Expression> 

--------------------------------------------------------------------------------------------
ORM

براي ساخت جدول در پايگاه داده داخل شل دستور زير را مينويسيم 


python manage.py startapp appname(ex:products)


سپس داخل محيط كد در قسمت تنظيمات قسمت اينستال اپ اسم اپ را وارد كنيم 


vscode---->setting---->installedApp----->add a appname(ex:products)


بعد اين كار خودش برامون مدل ميسازه
داخل مدل ميريم و كلاس مدنظرمون را با ارث بري از مدل . مدلز ميسازيم بعدش ميايم اتريبيوت ها يا همون كالم هاي جدولمون را با استفاده از مدل  تعريف ميكنيم 


Class Products(models.Model):

     name=models.charfield(max_lenght=100)

     price=models.INTEGERFIELD()


اول بايد كانكشنمون با ديتايس را انجام بديم پس ميريم داخل تنظيمات قسمت ديتا بيس تنظيمات زير را انجام ميديم


DATABASES = {

    'default': {

        'ENGINE': 'django.db.backends.mysql',

        'NAME':"bookshop",

        "USER":"root",

        "PASSWORD":"mmsj137779",

        "HOST":'127.0.0.1',

        'PORT':'3306'


يوزر و پس  درست وارد كنيم 

در مرحله بعد بايد install mysql client 


in powershell:

 pip install mysqlclient

هر تغيير كه ميخوايم در دي بي داشته باشيم اول بايد تغييرات را به جنگو بفهمونيم با دستور مايگريشن


python manage.py makemigrations


با اجراي دستور بالا وقتي بريم داخل محيط كد در فولدر پروداكت داخل فولدر مايگريشنز ميبينيم كه يك فايل پايتوني اييشيالايز درست كرده اين همون بك اپ هست 
حالا الان بايد تغييرات را ثبت نهايي كنيم تا در پايگاه داده لحاظ بشه 
با دستور:


python manage.py migrate

وقتي هم كه بريم داخل پايگاه داده و اپديت كنيم ميبينيم كه جداول مختلفي از جمله پروداكت را برامون ساخته 






