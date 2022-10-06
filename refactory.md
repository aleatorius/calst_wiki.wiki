extract name of the property. 

Exercise.cs, 28 line
```
Property type = Properties.FirstOrDefault(m => m.Key == "Type");
			if (type !=null && type.Value == "MinimalPair" && sounds != null)
```

![image](https://user-images.githubusercontent.com/4352295/194287864-59001c92-d2e1-4cc9-9210-5d345437e687.png)

![image](https://user-images.githubusercontent.com/4352295/194287935-62a7de3f-7a53-48fb-b364-7ae8eb41356d.png)


C:\Source\Repos\CalstEnglish\Calst\Infrastructure\ViewModels\ExerciseSelectorViewModel.cs

![image](https://user-images.githubusercontent.com/4352295/194330969-09defdc7-05f8-4a7e-a05c-d108d624be31.png)






![image](https://user-images.githubusercontent.com/4352295/194331356-f976acec-caa6-403d-8f86-08298f6a10c9.png)

confusion box initialization:
![image](https://user-images.githubusercontent.com/4352295/194333505-3cf36622-46cc-46b1-ac6f-e304342cedd5.png)


nonword case:
C:\Source\Repos\CalstEnglish\Calst\Controllers\ExercisesController.cs
![image](https://user-images.githubusercontent.com/4352295/194341930-3c9470ee-c4e6-4c9f-b824-50b1b5a7f062.png)




```
	else{
							cgmp.type = "MP";
							trials = cgmp.GetTrialsMP(exercise.ConfusionBoxes.Where(m => m.DialectId == dialectId).ToList(), dialect.Name);
						}
```
