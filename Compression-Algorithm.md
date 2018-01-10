I've designed a lossy compression algorithm that outperforms standard JPEG compression for a wide class of images. It uses certain properties of Hilbert curves to capitalize on the fact that approximations to a function using the first few coefficients of the Fourier transform converge faster if the function is continuous. Because of this, I'm calling this method "Hilbert compression" until I can think of a better name.

Here's Hilbert compression compared to JPEG compression:
![Comparison of methods](https://github.com/SilasLock/Hilbert-Compression/blob/master/Comparison%20of%20methods.png)