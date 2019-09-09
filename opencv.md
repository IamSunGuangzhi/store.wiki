# OpenCV+GPU+IPP

### 英特尔® 高性能多媒体函数库（英特尔® IPP）
- 收费   
- 如果安装了IPP，那么OpenCV将会通过自动载入IPP动态链接库来获取IPP的优势，来提升速度。   
- 简单地性能测试   
系统: P4(2.6G) 512MB XP VC6    
测试图像: 768×576 8UC1    
循环100次    
测试函数 cvSmooth(CV_GAUSSIAN,31*31) 2493ms(with IPP) 5498ms(without IPP)    
测试函数 cvSobel(7*7) 1674ms(with IPP) 1672ms(without IPP)    
测试函数 cvCanny(3*3) 2901ms(with IPP) 3385ms(without IPP)    
可以看出不同函数优化的程度不一样, cvSmooth优化程度很高, 性能提升50%多, cvSobel基本没有变化.    
- 实例
```c++
#include <cv.h>
#include <highgui.h>
#include <ipp.h>
#include <iostream>

// file example.bmp in our images directory
char name[] = "example.bmp";
int main()
{
  Ipp8u *gray = NULL; // we define an Ipp8u image pointer gray
  IppiSize size; // size of our image
  IplImage* img = NULL; // new IplImage structure img
  CvSize sizeImg;
  int i = 0, j = 0;
  size.width = 640;
  size.height = 480;
  gray = (Ipp8u *) ippsMalloc_8u( size.width * size.height );
  for ( i = 0; i < size.height; i++ )
  {
    for ( j = 0; j < size.width; j++ )
    {
      *( gray + i * size.width + j ) = (Ipp8u) abs( 255 * cos( (Ipp32f) ( i * j ) ) );
    }
  }
  sizeImg.width = size.width;
  sizeImg.height = size.height;
  img = cvCreateImage( sizeImg, 8, 1 );
  cvSetImageData( img, gray, sizeImg.width );
  // create window with title "image"
  cvNamedWindow( "image", 0 );
  // display img in window "image"
  cvShowImage( "image", img );
  // wait for key to close the window
  cvWaitKey(0);
  // destroy open window
  cvDestroyWindow( "image" );
  // memory release with IPP
  ippsFree( gray );
  // memory release with OpenCV
  img->imageData = NULL;
  cvReleaseImage( &img );
  return 0;
}
```

### cv::cuda::GpuMat
opencv2:`cv::gpu::GpuMat`   
opencv3:`cv::cuda::GpuMat`   
GpuMat:和Mat相比，GpuMat多了两个成员函数upload和download，分别用于把数据从内存上传(通过总线传输)到显存和从显存下载(通过总线传输)到内存。   
GpuMat仅支持二维数据。   
GpuMat存储时字节对齐，为了提高访问速度。   
```c++
const int rows = 16*50;
const int cols = 16*60;
const int type = CV_8UC3;
 
//第一种
GpuMat gpuMat;
//第二种
GpuMat gpuMat1(rows,cols,type);
GpuMat gpuMat2(Size(cols,rows),type);
//第三种，
GpuMat gpuMat3(rows,cols,type,Scalar(0,255,0));
GpuMat gpuMat4(Size(cols,rows),type,Scalar(0,255,0));
//第四种
GpuMat gpuMat5 = gpuMat1;
//第五种
uchar *data = new uchar[rows*cols*3]();//像素个数乘以3
GpuMat gpuMat6(rows,cols,type,data);
GpuMat gpuMat7(Size(cols,rows),type,data);
//第六种
Range rowRange(0,16*10),colRange(0,16*10);
GpuMat gpuMat8(gpuMat1,rowRange,colRange);
Rect rect(0,0,16*10,16*10);
GpuMat gpuMat9(gpuMat1,rect);
//第七种
Mat mat(rows,cols,type,Scalar(0,255,0));
GpuMat gpuMat10(mat);
```
```c++
//! 把arr中的数据上传到GpuMat，上传完成前会阻塞当前线程
void upload(InputArray arr);
 
//! 异步地把arr中的数据上传到GpuMat，不会阻塞当前线程
void upload(InputArray arr, Stream& stream);
 
//! 把GpuMat中的数据下载到dst，下载完成前会阻塞当前线程
void download(OutputArray dst) const;
 
//! 异步地把GpuMat中的数据下载到dst，下载完成前不会阻塞当前线程
void download(OutputArray dst, Stream& stream) const
```
示例：
```c++

//main.cpp
#include <iostream>
//--------------------OpenCV头文件---------------
#include <opencv2/opencv.hpp>
#include <opencv2/core/version.hpp>
using namespace cv;
 
#if CV_VERSION_EPOCH == 2
#define OPENCV2
#include <opencv2/gpu/gpu.hpp>
namespace GPU = cv::gpu;
 
#elif CV_VERSION_MAJOR == 3
#define  OPENCV3
#include <opencv2/cudaimgproc.hpp>
namespace GPU =  cv::cuda;
 
#else
#error Not support this OpenCV version
#endif
//--------------------OpenCV头文件---------------
 
using namespace std;
 
int main() {
    // 首先要检查是否CUDA模块是否可用
    if(GPU::getCudaEnabledDeviceCount()==0){
        cerr<<"此OpenCV编译的时候没有启用CUDA模块"<<endl;
        return -1;
    }
 
    const int rows = 16*50;
    const int cols = 16*60;
    const int type = CV_8UC3;
 
    // 初始化一个黑色的GpuMat
    GPU::GpuMat gpuMat(rows,cols,type,Scalar(0,0,0));
    // 定义一个空Mat
    Mat dst;
    // 把gpuMat中数据下载到dst(从显存下载到内存)
    gpuMat.download(dst);
    // 显示
    imshow("show",dst);
    waitKey(0);
 
    // 读取一张图片
    Mat arr = imread("../file.png");
    imshow("show",arr);
    waitKey(0);
 
    // 上传到gpuMat(若gpuMat不为空，会先释放原来的数据，再把新的数据上传上去)
    gpuMat.upload(arr);
    // 定义另外一个空的GpuMat
    GPU::GpuMat gray;
    // 把gpuMat转换为灰度图gray
    GPU::cvtColor(gpuMat,gray,CV_BGR2GRAY);
    // 下载到dst，如果dst不为空，旧数据会被覆盖
    gray.download(dst);
    // 显示
    imshow("show",dst);
    waitKey(0);
    return 0;
```
PtrStepSz和PtrStep是两个轻量级的类，一般作为CUDA核函数的参数，为了提高性能而设计(越简单，复制的代价越小)。
示例：访问GpuMat每一个元素
```c++
// main.cu
#include "common.h"
 
//---------------------CUDA头文件----------------
#include <cuda.h>
#include <cuda_runtime.h>
#include <device_launch_parameters.h>
//---------------------CUDA头文件----------------
 
/**
 * CUDA kernel,在GPU上执行的函数。
 * 上千个线程都是执行这个函数，每个Thread根据全局id作为坐标来访问像素
 * @param src 类型是PtrStepSz<uchar3>，相当于是GpuMat的精简版
 */
__global__ void kernel(GPU::PtrStepSz<uchar3> src){
    int i = threadIdx.x + blockIdx.x * blockDim.x;  // thread在x方向的全局索引，也就是列坐标
    int j = threadIdx.y + blockIdx.y * blockDim.y;  // thread在y方向的全局索引，也就是行坐标
    if (i ==0 && j==0)
        printf("Grid size: (%d, %d)\n", gridDim.x, gridDim.y);  //可用printf来debug
    if(j<src.rows && i<src.cols)                    //! 要判断是否越界！！！
        src(j,i) = make_uchar3(j%255,i%255,255);    // 访问一个像素的方式是src(行坐标,列坐标)
    __syncthreads();                                // 同步所有线程
}
 
int main() {
    const int rows = 16*10;
    const int cols = 32*10;
    if(GPU::getCudaEnabledDeviceCount()==0){
        cerr<<"此OpenCV编译的时候没有启用CUDA模块"<<endl;
        return -1;
    }
    // 定义一个纯黑GpuMat
    GPU::GpuMat gpuMat(rows,cols,CV_8UC3);
    // 每个block共有8*16个线程
    dim3 threadsPerBlock(8, 16); // blockDim.x = 8, blockDim.y = 16
    printf("Block size: (%d, %d)\n", blockDim.x, blockDim.y);
 
    // 计算竖直需要多少个block
    uint block_num_vertical = (rows+threadsPerBlock.y-1)/threadsPerBlock.y;
    // 计算水平需要多少个block
    uint block_num_horizontal = (cols+threadsPerBlock.x-1)/threadsPerBlock.x;
    dim3 numBlocks(block_num_horizontal, block_num_vertical);  // gridDim.x=numBlocks.x, gridDim.y=numBlocks.y
 
    // 调用kernel，gpuMat的类型会自动转换为PtrStepSz<uchar3>
    kernel<<<numBlocks,threadsPerBlock>>>(gpuMat);
    // 从显存把数据下载到内存
    Mat local;
    gpuMat.download(local);
    // 显示
    imshow("s",local);
    imwrite("s.jpg",local);
    waitKey(0);
    return 0;
}
```

```c++
// 初始化一个黑色的GpuMat
    GPU::GpuMat gpuMat(rows,cols,type,Scalar(0,0,0));
 
    // 浅复制，gpuMat或gpuMat1两者的数据指针指向同一块区域
    GPU::GpuMat gpuMat1 = gpuMat;
 
    // 深复制,gpuMat2和gpuMat3的数据指针指向的数据区域和gpuMat的不同
    GPU::GpuMat gpuMat2 = gpuMat.clone();
    GPU::GpuMat gpuMat3;
    gpuMat.copyTo(gpuMat3);
```
