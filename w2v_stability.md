# Сравнение моделей

w2v тренировался на корпусе [all_mid](https://drive.google.com/drive/folders/0B5ywAxhZEHKTVk1sOEdYWnMtMU0) от Ильи с размерностью 200 и 10 итерациями. 

## Метрики
### 1.
Будем рассматривать точки из пересечения словарей моделей. Зафиксируем одну точку и рассмотрим ее эпсилон-окрестность (т.е. точки к-рые ближе, чем эпсилон). Сравним с результатом для второй модели. Будем штрафовать а) появление точки, которой не было; б) исчезновение точки, которая была. Нормируем на количество поучаствовавших точек. 

Проделывается для всех точек из пересечения словарей или для случайного подмножества и усредняется. На графике ниже для синей и зеленой кривых берется подмножество длины 1000, для красной --- весь словарь. Errorbar = Variance.

Чем ближе к нулю, тем лучше.
![](https://github.com/ilya-shenbin/chars2word2vec/blob/master/w2v_stability/wiki_figs/plot_ed.png)
Здесь и далее 0 соответствует модели с полным словарем, но с другой инициализацией.

### 2.
Первая модель --- эталонная, вторая --- тестируемая. Берем слово, отсутствующее в словаре тестируемой модели. Смотрим его topn наиболее близких в эталонной модели. Затем берем из эталонной модели соответствующий вектор и смотрим topn  наиболее близких в тестируемой модели для этого вектора. Сравниваем по отношению количества слов в пересечении к общему количеству.

Проделывается для всех точек из пересечения словарей или для случайного подмножества и усредняется. На графике ниже для синей и зеленой кривых берется подмножество длины 1000, для красной --- весь словарь. Errorbar = Variance.

Чем ближе к единице, тем лучше.
![](https://github.com/ilya-shenbin/chars2word2vec/blob/master/w2v_stability/wiki_figs/plot_cs.png)

### 3.
Берем и тупо считаем scipy.spatial.distance.cosine между векторами, соответствующими одному и тому же слову в разных моделях. Проделываем для каждого слова из пересечения словарей, усредняем. Дисперсия здесь тоже есть, нужно разглядеть :)
![](https://github.com/ilya-shenbin/chars2word2vec/blob/master/w2v_stability/wiki_figs/plot_dv.png)
Здесь в точке 0 выброс, не надо на него смотреть. Поленился выкидывать модель с другой инициализацией, которая была нужна в предыдущих двух случаях.

***
Напоследок посмотрим, как min_count влияет на значение метрики в нуле, т.е. когда модели обучены на одном и том же корпусе, но при разной инициализации.
![](https://github.com/ilya-shenbin/chars2word2vec/blob/master/w2v_stability/wiki_figs/plot_mincount.png)

***

## Метрики
Пока смотрел по двум наиболее простым:

1. _**Для моделей с одинаковой размерностью.**_ Cosine similarity двух векторов разных моделей, соответствующих одному и тому же ключу из словаря (точнее, из пересечения словарей моделей). Результаты для каждого ключа помещаются в массив, считаются статистики. 

2. Для каждого ключа из пересечения словарей берется top N соседей согласно первой модели. Смотрим на модуль разности расстояния от ключа до соседа в первой и второй моделях (получается массив длины N для каждого ключа). Конкатенируем, считаем статистики. На то, что каждое расстояние фигурирует два раза, предлагается пока забить.

Для первой метрики кажется надо смотреть больше на меры разброса, для второй -- на средние.

## Результаты сравнения
Модели и тексты лежат здесь: https://yadi.sk/d/LPHx1eyhxpaPy.
Размер словаря 16039, число слов 939694.

### seed=7 vs seed=2 (size=200)
Cosine distances between vectors corresponding to the same token in model0 and model1:

	median: 1.02042130538
	mean: 1.01703311678
	variance: 0.0050535410828
	std deviation: 0.0710882626233

Distances between each token in vocab and its 10 most similar. Abs deviation of distances between models:

	median: 0.0373192394265
	mean: 0.0477459573157
	variance: 0.00169415362807
	std deviation: 0.0411600975226

### size=200 vs size=20
Distances between each token in vocab and its 10 most similar. Abs deviation of distances between models:

	median: 0.0325636001424
	mean: 0.0409220489648
	variance: 0.00122503512232
	std deviation: 0.0350005017439

### выкинули 20%, size=200
	
	model0: data_processed.txt_size=200_seed=7.model
	model1: data_processed_20.txt_size=200_seed=7.model
	Shared tokens: 12331

Cosine distances between vectors corresponding to the same token in model0 and model1:

	median: 0.375364682094
	mean: 0.388407871618
	variance: 0.00669588896955
	std deviation: 0.0818284117501

Distances between each token in vocab and its 10 most similar. Abs deviation of distances between models:

	median: 0.0365112193809
	mean: 0.0462367828318
	variance: 0.00170752092785
	std deviation: 0.0413221602515

### выкинули 40%, size=200

	model0: data_processed.txt_size=200_seed=7.model
	model1: data_processed_40.txt_size=200_seed=7.model
	Shared tokens: 8726

Cosine distances between vectors corresponding to the same token in model0 and model1:

	median: 0.690377791308
	mean: 0.696975934157
	variance: 0.00527343456694
	std deviation: 0.0726184175464

Distances between each token in vocab and its 10 most similar. Abs deviation of distances between models:

	median: 0.0880628934856
	mean: 0.0929324584845
	variance: 0.0028257358823
	std deviation: 0.0531576512113
