## SQL-kommandoer til easyRights

select id from [dbo].[Languages]
where Name = 'Spanish'
--> 5

select id from [dbo].[Languages]
where Name = 'Italian'
--> 4

dbo.Words: Vokabulardel

SELECT * FROM [dbo].[Narrators] gir følgende resultat:

<img width="1051" alt="image" src="https://user-images.githubusercontent.com/102365501/167104682-66c2d0a6-407d-45da-a815-9c15c4bf0180.png">
<img width="1051" alt="image" src="https://user-images.githubusercontent.com/102365501/167104877-9f050735-4005-432c-9f96-08bb2736fd3a.png">
<img width="1051" alt="image" src="https://user-images.githubusercontent.com/102365501/167104980-4cbda634-3c4f-44e3-8277-4628b6c66a12.png">


INSERT dbo.[dbo].[Narrators] (Id, Sex, UserId, Age, Text, Verified, NativeDialect_Id)
VALUES (
