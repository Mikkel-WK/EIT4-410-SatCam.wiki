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
More text TBD

Colour image compression in MatLab
```MatLab
clear all, close all, clc
A=imread('C:\Users\mikke\OneDrive\Billeder/IMG_2393.jpg');
%B=rgb2gray(A);
RC=A(:,:,1);
GC=A(:,:,2);
BC=A(:,:,3);
figure
imagesc(A-256)
set(gcf,'Position',[1500 100 size(A,2) size(A,1)])

%%FFT Red
RCt=fft2(RC);
Flow = log(abs(fftshift(RCt))+1);
%imshow(256-mat2gray(Flow),[]);
%set(gcf,'Position',[1500 100 size(A,2) size(A,1)])

%FFT Green
GCt=fft2(GC);
Flow = log(abs(fftshift(GCt))+1);

%FFT Blue
BCt=fft2(BC);
Flow = log(abs(fftshift(BCt))+1);

%Sort Red
RCtsort = sort(abs(RCt(:)));

%Sort Green
GCtsort = sort(abs(GCt(:)));

%Sort Blue
BCtsort = sort(abs(BCt(:)));

counter = 1;
for keep=[0.99 .05 .01 .002];
    subplot(2,2,counter)
    thresh_red = RCtsort(floor((1-keep)*length(RCtsort)));
    thresh_green = GCtsort(floor((1-keep)*length(GCtsort)));
    thresh_blue = BCtsort(floor((1-keep)*length(BCtsort)));
    ind_red = abs(RCt)>thresh_red;
    ind_green = abs(GCt)>thresh_blue;
    ind_blue = abs(BCt)>thresh_green;
    RCtlow = RCt.*ind_red;
    GCtlow = GCt.*ind_green;
    BCtlow = BCt.*ind_blue;
    Rlow = uint8(ifft2(RCtlow));
    Glow = uint8(ifft2(GCtlow));
    Blow = uint8(ifft2(BCtlow));
    imshow(cat(3, Rlow, Glow, Blow))
    title(['',num2str(keep*100),'%'],'FontSize',36)
    counter = counter + 1;
end
set(gcf,'Position',[1750 100 1750 2000])
```