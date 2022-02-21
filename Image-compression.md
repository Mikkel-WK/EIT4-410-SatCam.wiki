# Image compression in MatLab
Text TBD
```matlab
clear all, close all, clc
A=imread('C:\Users\mikke\OneDrive\Billeder/IMG_2393.jpg');
B=rgb2gray(A);
figure
imagesc(A-256)
set(gcf,'Position',[1500 100 size(A,2) size(A,1)])

%%FFT
Bt=fft2(B);
Flow = log(abs(fftshift(Bt))+1);
imshow(256-mat2gray(Flow),[]);
set(gcf,'Position',[1500 100 size(A,2) size(A,1)])

Btsort = sort(abs(Bt(:)));
counter = 1;
for keep=[0.99 .05 .01 .002];
    subplot(2,2,counter)
    thresh = Btsort(floor((1-keep)*length(Btsort)));
    ind = abs(Bt)>thresh;
    Atlow = Bt.*ind;
    Alow = uint8(ifft2(Atlow));
    imshow(256-Alow)
    title(['',num2str(keep*100),'%'],'FontSize',36)
    counter = counter + 1;
end
set(gcf,'Position',[1750 100 1750 2000])
```