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

### GPU