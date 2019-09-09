# 如何使用libtorch
```c++
    //mat 转为 tensor
    cv::Mat img = cv::imread(location, 1);
    cv::resize(img, img, cv::Size(224, 224), cv::INTER_CUBIC);
    torch::Tensor img_tensor = torch::from_blob(img.data, {img.rows, img.cols, 3}, torch::kByte);
    img_tensor = img_tensor.permute({2, 0, 1});

    //tensor 转为 mat
    auto sizes = tensor.sizes();
    return cv::Mat{sizes[0], sizes[1], CV_32FC(sizes[2]), tensor.data()};
    //或者
    cv::Mat cv_mat = cv::Mat::eye(3,3,CV_32F);
    torch::Tensor tensor = torch::zeros({3, 3}, torch::kF32);
    std::memcpy(tensor.data_ptr(), cv_mat.data, sizeof(float)*tensor.numel());

    //inefficiency
    tensor.item().toInt();
    //最好使用 memcpy
    torch::kCUDA;
    //最好使用at::kCUDA
    
    //使用GPU
    tensor.to(torch::DEVICE(at::kCUDA, 0));

    //使用好cpu和gpu混合计算
    //加载模型
     torch::jit::script::Module module = torch::jit::load(argv[1]);

    //模型调用
    std::vector<torch::jit::IValue> input;
    input.push_back(data);  //data是tensor类型
    model.forward(input).toTensor()
    //或者
    model.forward({data}).toTensor()

    //多线程针对libtorch使用GPU并行计算，没有加速效果
    //对于同一GPU可以使用多进程并行
    //libtorch(c++) 与 pytorch(python) 在GPU上面运行模型，没有明显加速效果，几乎和python速度一致
    //titan XP 比 2080 Ti 计算性能差一倍


```