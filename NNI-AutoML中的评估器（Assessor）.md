Assessor是自动机器学习的重要模块，通过一定的规则来预测后续实验的性能，从而提前终止那些可能性能欠佳的实验。   
Assessor 从 Trial 中接收中间结果，并决定此 Trial 是否应该终止。 一旦 Trial 满足提前终止条件，Assessor 将终止此 Trial。   
在NNI中，内置了两种Assessor：   
### Median Stop Assessor
Medianstop 是一种简单的提前终止策略， 如果 Trial X 的在步骤 S 的最好目标值比所有已完成 Trial 的步骤 S 的中位数值明显要低，就会停止运行 Trial X。   
##### 建议场景：   
适用于各种性能曲线，可用到各种场景中来加速优化过程。   
##### 参数：   
 - optimize_mode (maximize 或 minimize, 可选, 默认值为 maximize) - 如果为 'maximize', Assessor 会在结果小于期望值时终止 Trial。 如果为 'minimize'，Assessor 会在结果大于期望值时终止 Trial。
 - start_step (int, 可选, 默认值为 0) - 只有收到 start_step 个中间结果后，才开始判断是否一个 Trial 应该被终止。

##### 使用样例：   
```yaml
# config.yml
assessor:
    builtinAssessorName: Medianstop
    classArgs:
      optimize_mode: maximize
      start_step: 5
```

### Curve Fitting Assessor
Curve Fitting Assessor 是一个 LPA (learning, predicting, assessing，即学习、预测、评估) 的算法。 如果预测的 Trial X 在 step S 比性能最好的 Trial要差，就会提前终止它。 此算法中采用了 12 种曲线来拟合精度，所有学习曲线模型通过加权线性混合被合并到了单个，更强大的模型中   
通过学习历史数据来确定新的组合参数向量的最大概率值，来预测后面的 Trial 性能，并停止不好的 Trial 来节省计算资源。   
具体来说，该算法有学习、预测和评估三个阶段：   
 - 步骤 1：学习。 从当前 Trial 的历史中学习，并从贝叶斯角度决定权值向量。 首先，使用最小二乘法 (由 fit_theta 实现) 来节省时间。 获得参数后，过滤曲线并移除异常点（由 filter_curve 实现）。 最后，使用 MCMC 采样方法 (由 mcmc_sampling 实现) 来调整每个曲线的权重。 至此，确定了权值向量中的所有参数。   
 - 步骤 2：预测。 用权值向量和混合模型公式，在目标位置（例如 epoch 的总数）来计算期望的最终结果精度（由 f_comb 实现）。
 - 步骤 3：如果拟合结果没有收敛，预测结果会是 None，并返回 AssessResult.Good，待下次有了更多精确信息后再次预测。 此外，会通过 predict() 函数获得正数。如果该值大于 历史最好结果 * THRESHOLD(默认为 0.95)，则返回 AssessResult.Good，否则返回 AssessResult.Bad。

##### 建议场景
适用于各种性能曲线，可用到各种场景中来加速优化过程。 更好的地方是，它能处理并评估性能类似的曲线。
##### 参数
 - epoch_num (int, 必需) - epoch 的总数。 需要此数据来决定需要预测点的总数。
 - optimize_mode (maximize 或 minimize, 可选, 默认值为 maximize) - 如果为 'maximize', Assessor 会在结果小于期望值时终止 Trial。 如果为 'minimize'，Assessor 会在结果大于期望值时终止 Trial。
 - start_step (int, 可选, 默认值为 6) - 只有收到 start_step 个中间结果后，才开始判断是否一个 Trial 应该被终止。
 - threshold (float, 可选, 默认值为 0.95) - 用来确定提前终止较差结果的阈值。 例如，如果 threshold = 0.95, optimize_mode = 
 - maximize，最好的历史结果是 0.9，那么会在 Trial 的预测值低于 0.95 * 0.9 = 0.855 时停止。

##### 使用样例
```yaml
assessor:
    builtinAssessorName: Curvefitting
    classArgs:
      # (必须) epoch 的总数。
      # 需要此数据来决定需要预测的点。
      epoch_num: 20
      # (可选) 选项: maximize, minimize
      *  optimize_mode 的默认值是 maximize
      optimize_mode: maximize
      # (可选) 为了节约计算资源，在收到了 start_step 个中间结果后，才开始预测。
      # start_step 的默认值是 6。
      start_step: 6
      # (可选) 决定是否提前终止的阈值。
      # 例如，如果 threshold = 0.95, optimize_mode = maximize，最好的历史结果是 0.9，那么会在 Trial 的预测值低于 0.95 * 0.9 = 0.855 时停止。
      * 阈值的默认值是 0.95。
      # 注意：如果选择了 minimize 模式，要让 threshold >= 1.0 (如 threshold=1.1)
      threshold: 0.95
      # (可选) gap 是两次评估之间的间隔次数。
      # 例如：如果 gap = 2, start_step = 6，就会评估第 6, 8, 10, 12... 个中间结果。
      * gap 的默认值是 1。
      gap: 1
```

### 自定义Assessor: Average Stop Assessor   
Median Stop根据中位数来判断是否终止，我们将其修改为根据平均数判断。
 - 创建自定义Assessor的目录，包含：
```shell
__init__.py
averagestop_assessor.py
```
 - 编辑averagestop_assessor.py，这部分可以直接复制medianstop中的内容
将Assessor命名为AveragestopAssessor，因为我们的总体思路和Median Stop是相同的，所以Assessor的init函数和参数直接和Medianstop一样即可。   
之后我们将assess_trial函数中的median修改为average_value，取之前实验的平均值：
```python 
def assess_trial(self, trial_job_id, trial_history):
    ...
       if self.high_better:
           #median = avg_array[(len(avg_array)-1) // 2]
           average_value = sum(avg_array) / len(avg_array)
           #return AssessResult.Bad if best_history < median else AssessResult.Good
           return AssessResult.Bad if best_history < average_value else AssessResult.Good
       else:
           #median = avg_array[len(avg_array) // 2]
           average_value = sum(avg_array) / len(avg_array)
           #return AssessResult.Bad if best_history > median else AssessResult.Good
           return AssessResult.Bad if best_history > average_value else AssessResult.Good
    ...
```
 - 在config.yml文件添加我们自定义的Assessor：
```yaml
assessor:
  codeDir: /home/gxllii/averagestop_assessor
  classFileName: averagestop_assessor.py
  className: AveragestopAssessor
  classArgs: #自定义的参数
    optimize_mode: maximize
    start_step: 5
```


