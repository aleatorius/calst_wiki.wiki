## SQL-kommandoer til easyRights

select id from [dbo].[Languages]
where Name = 'Spanish'
--> 5

select id from [dbo].[Languages]
where Name = 'Italian'
--> 4

dbo.Words: Vokabulardel

select Text, Id, UserId, Sex from [dbo].[Narrators]
