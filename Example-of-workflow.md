# Strain Calculation

In the folder _Examples_ the three following scripts are found: `import_scan.m`, `alignment.m`
and `qspace_calculation.m`.

## Importing

The first thing to do is to configure the neccessary paths. `user_path` is the general path for the user and is just used to simplify the remaining paths. `nanomax_preprocessing_path` refers to the path of the nanomax_preprocessing directory. In this case, it is in the user's _Documents_ folder. `data_path` refers to the path to where the raw data is stored, which in this case is another user's files. Then, the `nanomax_preprocessing` directory is added to the MATLAB path in order to use the functions and class definition.

``` matlab
clear;
close all;
clc;

user_path = '/home/jlastow/Documents/';
data_path = '/lunarc/nobackup/users/dzhigd/Data/MAXIV/NanoMax/2019032008/raw/sample_GaSb_W';
nanomax_preprocessing_path = fullfile(user_path,'nanomax_preprocessing');

% add class definitions and functions 
addpath(fullfile(nanomax_preprocessing_path,'functions'));
addpath(fullfile(nanomax_preprocessing_path,'functions/openFunctions'));
addpath(fullfile(nanomax_preprocessing_path,'classDef'));
addpath(fullfile(nanomax_preprocessing_path,'gui'));
```

After that, a batch is initialized. An array of scan numbers to process is created. For the batch of scans chosen (185-215), the variable _gonphi_, which is specific for NanoMAX, ranges from 5 to 5.60. 

``` matlab
% Batch initialization 
scan_numbers = 185:215;

% Variable parameters go here
gonphis      = [5 5.02 5.04 5.06 5.08 5.10 5.12 5.14 5.16 5.18 5.20 5.22 5.24 5.26 5.28...
                5.30 5.32 5.34 5.36 5.38 5.40 5.42 5.44 5.46 5.48 5.50 5.52 5.54 5.56...
                5.58 5.60]; 
```
For each scan in the array created before, the following procedure is employed. Generic input parameters are stored in `input_param`. More information about importing scans can be found on the wiki page [Importing a scan](https://github.com/DzhigaevD/nanomax_preprocessing/wiki/Importing-a-scan). In this case, the batch of scans have fluorescence data from the xspress3 detector and diffraction data from the merlin detector. The pil100k detector is not used and is therefore commented out. Some corrections to the data are made before saving. 

``` matlab
for scanN = 1:numel(scan_numbers)
    fprintf('Current scan processing: %d\n',scan_numbers(scanN));

    input_param.beamline_id         = 'nanomax';

    % Data Input Routing 
    input_param.pre_path_data       = data_path; % General data folder
    input_param.sample_name         = 'Sample1';
    input_param.scan_number         = scan_numbers(scanN);
    input_param.master_file_nanomax = fullfile(data_path, 'sample_GaSb_W.h5');
    input_param.save_diff           = 0;
    
    input_param.mask_path           = fullfile(user_path, 'data/mask.mat');
    

    % Experiment parameters 
    input_param.nanomax.gonphi          = gonphis(scanN);
    input_param.scan.type               = 'flyscan' %flyscan or dmesh
    input_param.crop_flag               = 0;
   
    % Misc Data Routing 
    input_param.save_folder       = fullfile(user_path,'data/analysis/sample_GaSb_W');
    input_param.save_formats      = 'mat';

    mkdir(input_param.save_folder);
    
    input_param.detector_id         = 'merlin';
    scan_d = Scan(input_param);
    
    input_param.detector_id         = 'xspress3';
    scan_f = Scan(input_param);

%     input_param.detector_id         = 'pil100k';
%     scan_p = Scan(input_param);

    % Reading
    scan_d.create_path(input_param.pre_path_data);
    scan_d.read_nanomax_merlin;

    scan_f.create_path(input_param.pre_path_data);
    scan_f.read_nanomax_xspress3;
    
%     scan_p.create_path(input_param.pre_path_data);
%     scan_p.read_nanomax_pil100k;
    
        % Corrections
    scan_d.read_mask;
    scan_d.correct_mask_nanomax;
    scan_d.correct_flux;

%      scan_p.correct_flux; 
    
    % Saving
    scan_d.data = permute(scan_d.data,[2,1,3,4]); 
    scan_d.flip('lr'); 
    scan_d.save_data;

    scan_f.save_data; 
    
%     scan_p.save_data;
    
    disp('### Data import done! ###');
end
```

## Alignment
Due to the inherent effects of the measurement, alignment has to be done. First, the scans are aligned in themselves in order to appear straight. Then, they are aligned in respect to each other.

The array `scan_numbers` is set to specify which scans are to be aligned for drift. `path` refers to where the .mat-files are stored after importing. The scan is then loaded, aligned and saved.  
 
``` matlab
%% Align drift
clc;
clear all;

scan_numbers = 185:215;

for i=1:length(scan_numbers)
    path = sprintf('/home/jlastow/Documents/data/analysis/sample_GaSb_W/Sample1_%d/Sample1_%d_merlin.mat',scan_numbers(i),scan_numbers(i));
    load(path);
    scans(i) = obj;
    disp('Loaded scan.')
    scans(i).drift_align('x');
    scans(i).save_data;
    i
end
```

Then, again, the array `scan_numbers` is set to specify which scans are to be aligned. The function `align_scans` needs two input arguments, `template` and `compare`. `template` is an array of one scan to which all other scans will be compared to. `compare` is an array of the remaining scans. They are then aligned and saved.

``` matlab
%% Align angles

%clear all;
clc;

scan_numbers = 185:215

% Loading
for i=1:length(scan_numbers)
    path = sprintf('/home/jlastow/Documents/data/analysis/sample_GaSb_W/Sample1_%d/Sample1_%d_merlin.mat',scan_numbers(i),scan_numbers(i));
    load(path);
    if i == 1
        template(i) = obj
    else
        compare(i-1) = obj
    end
    disp('Loaded scan.')
    i
end

% Alignment
cumulative_offset = align_scans(template, compare)

% Saving data
for i=1:length(scan_numbers)
    if i == 1
        template(i).save_data;
    else
        compare(i-1).save_data;
    end
    i
end
```

Each scan is connected to a certain angle (_gonphi_). When the batch of scans is aligned, the data will be cropped in a way that the remaining data for each scan share the same dimensions. In this way, they can all be stored in one 5D-matrix where the 5th dimension is the _gonphi_ angle.  

``` matlab
%% Construct 5D matrix

clc;
clear all;

scan_numbers = 185:215;

for i=1:length(scan_numbers)
    path = sprintf('/home/jlastow/Documents/data/analysis/sample_GaSb_W/Sample1_%d/Sample1_%d_merlin.mat',scan_numbers(i),scan_numbers(i));
    load(path);
    fprintf('Loaded scan %d/%d', i, length(scan_numbers))
    data(:,:,:,:,i) = obj.data;
end

save('data185to215', 'data', '-v7.3')
```

To visualize the completeness of the data, a rocking curve is constructed. Each scan is integrated in four dimensions. The data point is stored in an array `integrated`, one data point for each angle. The rocking curve is then plotted. 

``` matlab
%% Rocking curve

scan_numbers = 184:215;
integrated = []

for i=1:length(scan_numbers)
    if i == 1
        template(i).integrate([1 2 3 4]);
        integrated(i) = template(i).data_integral;
    else
         compare(i-1).integrate([1 2 3 4]);
        integrated(i) = compare(i-1).data_integral;
    end
end

plot(integrated)
```
When plotting the rocking curve, we noticed that scans 203-207 had a much lower intensity. To double check for errors, the flux was plotted to see if there was a dip in photon flux during those scans.

``` matlab
%% Flux

scan_numbers = 202:208;

for i=1:length(scan_numbers)
    if i == 1
        flux_i = openh5attribute(template(i).data_meta.master_file_nanomax, sprintf('/entry%d/measurement/Ni6602_buff',template(i).data_meta.scan_number));
        nbr = template(i).data_meta.scan_number;
    else
        flux_i = openh5attribute(compare(i-1).data_meta.master_file_nanomax, sprintf('/entry%d/measurement/Ni6602_buff',compare(i-1).data_meta.scan_number));
        nbr = compare(i-1).data_meta.scan_number;
    end
    flux(:,:,i) = flux_i;
    figure();
    imagesc(flux_i')
    colorbar;
    title(nbr)
    flux_val(i) = squeeze(sum(flux_i,[1 2])); %integrated value
end

figure();
plot(flux_val)
```

## Qspace Calculation
When the 5D matrix is constructed, the batch is ready for Q-space calculation. 

Because we are working with large matrices, binning could sometimes be necessary. In this case, `binning_size` is set to 4, meaning that the resolution of the data will be reduced by a factor of 16.

``` matlab
%% Binning
binning_size = 4;
data_unbinned = data;

for ii = 1:size(data,3)
    for jj = 1:size(data,4)
        for kk = 1:size(data,5)
            convoluted = conv2(data(:,:,ii,jj,kk), ones(binning_size));
            convoluted_size = size(convoluted);
            data_binned(:,:,ii,jj,kk) = convoluted(binning_size:binning_size:convoluted_size(1), binning_size:binning_size:convoluted_size(2));
        end
    end
end  

data = data_binned;
clear data_binned;
```

``` matlab
%% Q-space calculation
data = double(data);

% Experiment parameters %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% NanoMax convention:
% gamma - horizontal detector
% delta - vertical detector
% gonphi - rotation about vertical axis
% gontheta - rotation about horizontal axis
nanomax.photon_energy   = 15000;
nanomax.gonphi      = [5 5.02 5.04 5.06 5.08 5.10 5.12 5.14 5.16 5.18 5.20 5.22 5.24 5.26 5.28...
                   5.30 5.32 5.34 5.36 5.38 5.40 5.42 5.44 5.46 5.48 5.50 5.52 5.54 5.56...
                   5.58 5.60]; % [deg] - can be a range of angles
nanomax.gontheta        = 0; % [deg] - can be a range of angles

nanomax.radius          = 1; % [m]
nanomax.delta           = 2.1; % [deg] these angles are corrected with the sign respecting the rotation rules
nanomax.gamma           = 13; % [deg] 
if exist('binning_size') ~= 0  
    nanomax.detector_pitch  = 55e-6*binning_size; % [m]
else
    nanomax.detector_pitch  = 55e-6;
end

nanomax.direct_beam     = [200,131];

nanomax.dPhi            = 0.02; % degrees

% Constants. They are needed for correct labeling of axes
h                       = 4.1357e-15;                                  % Plank's constant
c                       = 2.99792458e8;                                % Speed of light in vacuum

wavelength = h*c/nanomax.photon_energy;

k = 2*pi/wavelength; % wave vector

[hd,vd] = meshgrid(-size(data,2)*nanomax.detector_pitch/2:nanomax.detector_pitch:(size(data,2)/2-1)*nanomax.detector_pitch,...
    -size(data,1)*nanomax.detector_pitch/2:nanomax.detector_pitch:(size(data,1)/2-1)*nanomax.detector_pitch);

hd = hd+(size(data,2)/2-nanomax.direct_beam(2)).*nanomax.detector_pitch;
vd = vd+(size(data,1)/2-nanomax.direct_beam(1)).*nanomax.detector_pitch;
zd = ones(size(vd)).*nanomax.radius;

d = [hd(:),vd(:),zd(:)]';

r = squeeze(sqrt(sum(d.^2,1)));

hq = k*d(1,:)./r;
vq = k*d(2,:)./r;
zq = k*(1-d(3,:)./r);

q = [hq;vq;zq];

% Check the coordinate mapping - real space m, direct scattering
test = data(:,:,1,1,1);
figure;
scatter3(q(1,:),q(2,:),q(3,:),10,test(:),'fill','s');
xlabel('qh');
ylabel('qv');
zlabel('qz');
view(7.7549,53.9161);
% PROVED!
%

% Sample orientation matrix. Bounds the sample crystal with the laboratory frame
% Angles alpha beta gamma were manually adjusted so that known peaks 
% are exactly in their places

% X is horizontal, perp to the beam, Y is vertical

Rh = [1         0                    0; % detector rotation around horizintal axis 
      0         cosd(nanomax.delta) -sind(nanomax.delta);
      0         sind(nanomax.delta)  cosd(nanomax.delta)]; 

Rv = [cosd(nanomax.gamma)  0  sind(nanomax.gamma); % detector rotation around vertical axis 
      0                    1  0;
      -sind(nanomax.gamma) 0  cosd(nanomax.gamma)];

Rz = [cosd(0) -sind(0) 0; % detector rotation around beam axis 
      sind(0)  cosd(0)  0;
      0        0         1];

U = Rh*Rv*Rz;
    
qR = (U*q); % correct so far in real space

% Check the coordinate mapping - real space m, Bragg condition
figure;
scatter3(qR(1,:),qR(2,:),qR(3,:),10,test(:),'fill','s');
xlabel('qh');
ylabel('qv');
zlabel('qz');
view(7.7549,53.9161);
% PROVED!

%
% Initial coordinate of ki
ki = [0,0,k]';

kf = U*ki;

Q = kf-ki;

% Lab coordinate system: accosiated with the ki
QLab(1,:) = (qR(1,:)+Q(1));
QLab(2,:) = (qR(2,:)+Q(2));
QLab(3,:) = (qR(3,:)+Q(3));

scan.data_meta.QLab = QLab;

% Check the lab space mapping
% figure;
% scatter3(QLab(1,:),QLab(2,:),QLab(3,:),10,scan.data_average(:),'fill','s');
% xlabel('Qx');
% ylabel('Qy');
% zlabel('Qz');
% view(7.7549,53.9161);
% PROVED!

%
% Small corrections to misalignment of the sample
% Here the rocking curve should be introduced
% alpha
% beta

% Gonphi correction
alpha = 0;
beta = 0;
for ii = 1:length(nanomax.gonphi) %or gontheta
    % Rotations to bring the q vector into sample coordinate system
    Rsh = [1         0                       0; % detector rotation around horizintal axis 
           0         cosd(nanomax.gontheta) -sind(nanomax.gontheta);
           0         sind(nanomax.gontheta)  cosd(nanomax.gontheta)]; 

    Rsv = [cosd(-nanomax.gonphi(ii)+alpha)  0  sind(-nanomax.gonphi(ii)+alpha); % detector rotation around vertical axis 
           0                      1  0;
          -sind(-nanomax.gonphi(ii)+alpha)  0  cosd(-nanomax.gonphi(ii)+alpha)];

    Rsz = [cosd(0+beta) -sind(0+beta) 0; % detector rotation around beam axis 
           sind(0+beta)  cosd(0+beta)  0;
           0        0         1];

    Rs = Rsh*Rsv*Rsz; 

    % Sample coordinate system: accosiated with the ki
    QSample(:,:,ii) = Rs*QLab;
%     Qs = Rs*Q;
% 
%     modQSample = squeeze(sqrt(sum(Qs.^2,1))); %change alpha, beta until =H111
end

% scan.data_meta.QSample = QSample;

% Check the sample space mapping
figure;
for ii = 1:length(nanomax.gonphi)
    Q1 = squeeze(QSample(1,:,ii));
    Q2 = squeeze(QSample(2,:,ii));
    Q3 = squeeze(QSample(3,:,ii));
    t  = squeeze(sum(data(:,:,:,:,ii),[3,4]));
    
    scatter3(Q1(:),Q2(:),Q3(:),10,t(:),'fill','s');
    xlabel('Qx');ylabel('Qy');zlabel('Qz');
%     view(7.7549,53.9161);
    hold on;
end
view(0,0);
    view(0,90);
% PROVED!


% interpolate Q
scaleCoefficient = 1;

qx = squeeze(QSample(1,:,:));
qy = squeeze(QSample(2,:,:));
qz = squeeze(QSample(3,:,:));

dqX = scaleCoefficient*(2*pi*nanomax.detector_pitch/(nanomax.radius*wavelength));
dqY = scaleCoefficient*(2*pi*nanomax.detector_pitch/(nanomax.radius*wavelength));
dqZ = scaleCoefficient*(2*pi*nanomax.detector_pitch/(nanomax.radius*wavelength));

[Qx,Qy,Qz] = meshgrid(min(qx(:)):dqX:max(qx(:)), min(qy(:)):dqY:max(qy(:)),min(qz(:)):dqZ:max(qz(:)));
mkdir('Documents/data/analysis/qspace_full');
```
```matlab
%% ... and interpolation (which takes forever)
for ii = 1:size(data,4)
    tic;
    parfor (jj = 1:size(data,3),30)  
        t = squeeze(data(:,:,jj,ii,:));          
        F = TriScatteredInterp(qx(:),qy(:),qz(:),t(:));       
        lab_data = F(Qx,Qy,Qz);
        lab_data(isnan(lab_data))=0;
%                 denom = sum(lab_data(:));
%                 COM_qx(jj,ii) = sum(sum(sum(lab_data.*Qx)))/denom;
%                 COM_qz(jj,ii) = sum(sum(sum(lab_data.*Qz)))/denom;
%                 COM_qy(jj,ii) = sum(sum(sum(lab_data.*Qy)))/denom;

        q_data(:,:,jj,ii,:) = lab_data;
            %sprintf('Done [%d %d] /n',jj,ii);
            %com_data(:,jj,ii) = ndimCOM(lab_data,'auto');
    end    
    toc
end
   
save('Documents/data/analysis/qspace_full/q_data.mat','q_data','-v7.3');
% save('Documents/data/analysis/qspace_full/com_qx.mat','COM_qx','-v7.3');
% save('Documents/data/analysis/qspace_full/com_qz.mat','COM_qz','-v7.3');
% save('Documents/data/analysis/qspace_full/com_qy.mat','COM_qy','-v7.3');
```

```matlab
%%  Visualisation (3D Bragg peak)
clc;

v(:,:,:) = q_data(:,:,1,1,:);

p = patch(isosurface(Qx,Qy,Qz,v));
hold on;

m = data(:,:,1,1,1);
%scatter3(QSample(1,:,15),QSample(2,:,15),QSample(3,:,15),10,m(:),'fill','s');

% Plot settings
p.FaceColor = 'blue';
p.EdgeColor = 'none';
p.FaceVertexAlphaData = 0.5;
p.FaceAlpha = 'flat'; 
xlabel('Qx')
ylabel('Qy')
zlabel('Qz')
daspect([1 1 1])
%view(0,90); % Along beam direction
view(3);
axis tight
camlight 
lighting gouraud
```

```matlab
%% Strain and tilt

clc;

q_data_average = squeeze(mean(q_data,[3 4])); 
v = q_data_average;

COM_average = centerofmass(Qx,Qy,Qz,v);

figure();
p = patch(isosurface(Qx,Qy,Qz,v));
hold on;
plot3(out(1),out(2),out(3),'g*');

% Plot settings
p.FaceColor = 'blue';
p.EdgeColor = 'none';
p.FaceVertexAlphaData = 0.5;
p.FaceAlpha = 'flat'; 
xlabel('Qx')
ylabel('Qy')
zlabel('Qz')
daspect([1 1 1])
%view(0,90); % Along beam direction
view(3);
axis tight
camlight 
lighting gouraud

for i=1:size(q_data,3)
    for j=1:size(q_data,4)
        v(:,:,:) = q_data(:,:,i,j,:);
        COM = centerofmass(Qx,Qy,Qz,v);
        COMx = COM(1);
        COMy = COM(2);
        COMz = COM(3);
        
        q_mod_average = sqrt(COM_average(1)^2+COM_average(2)^2+COM_average(3)^2);
        q_mod = sqrt(COMx.^2+COMy.^2+COMz.^2);

        q_tilt_z(i,j) = asind(COMy./q_mod)-atand(COM_average(2)/COM_average(1));
        q_tilt_y(i,j) = asind((COMz)./q_mod)-atand(COM_average(3)/COM_average(1));
        q_strain(i,j) = q_mod_average./q_mod-1;
    end
end

for ii = 1:size(q_data,4)
    for jj = 1:size(q_data,3)
        map(ii,jj)= sum(sum(sum(squeeze(q_data(:,:,jj,ii,:)))));
    end
end
%%
map_threshold = 1.2e+06;
map_show = map>map_threshold;
%map_show = ones(10,13);

figure(); 
im0 = subplot(1,4,1); imagesc(map'.*map_show');
cmap = jet(256); cmap(1,:) = [0,0,0]; colormap(im0, cmap); colorbar; 
axis image; title('Bragg intensity');

im1 = subplot(1,4,2); imagesc(q_tilt_z.*map_show'); 
cmap = jet(256); cmap(179,:) = [0,0,0]; colormap(im1, cmap); colorbar; 
axis image; title('Tilt (y), [deg]');

im2 = subplot(1,4,3); imagesc(q_tilt_y.*map_show'); 
cmap = jet(256); cmap(1,:) = [0,0,0]; colormap(im2, cmap); colorbar; 
axis image; title('Tilt (z), [deg]');

im3 = subplot(1,4,4); imagesc(100*q_strain.*map_show'); 
cmap = jet(256); cmap(62,:) = [0,0,0]; colormap(im3, cmap); colorbar; 
axis image; title('Strain, [%]');
```