## Hi, I'm Shimla

I'm a final-year Computer Science and Engineering student at BRAC University in Dhaka, Bangladesh, finishing my B.Sc. in January 2027. I work on medical image analysis (brain MRI, chest X-ray and breast ultrasound), and most of my effort goes into one question: does a model still help once the evaluation is fair? That means strong baselines, patient- and site-level splits, external testing and honest uncertainty.

I'm applying for research-based MSc and PhD programs for Fall 2027, and I'm open to research internships and RA positions in medical imaging.

### Research

**Structural MRI and youth mental health** · undergraduate thesis · supervisor: Dr. Md. Khalilur Rahman
Does a T1-weighted brain MRI predict internalizing symptoms (anxiety, depression) better than age and sex alone? On 2,133 youths from 4 sites of the Healthy Brain Network, I compared FreeSurfer features, frozen ResNet18 embeddings and a 3D self-supervised model I trained from scratch, using repeated cross-validation, a held-out test set, leave-one-site-out validation and equivalence testing. MRI added no measurable signal over age and sex, while a positive control (predicting age from MRI) reached R² = 0.71. First author in a team of four. Code is private until the manuscript is out.

**Rare and unseen chest X-ray findings** · MIDL 2027 submission, under review · [code](https://github.com/tas0931/cxr-lt-design-choices)
A controlled factorial study on NIH-CXR-LT: five frozen encoders (ResNet50, DenseNet121, DINOv2, CLIP, BiomedCLIP), two heads, five long-tail losses and three seeds, plus zero-shot recognition of six unseen findings. Configurations are chosen on validation data only, with patient-level bootstrap confidence intervals and an external test on IU X-ray. Equal-contribution author with a BRAC University team.

**Breast ultrasound across hospitals** · independent project, paper in preparation
Does training a model to segment the lesion also help it classify the lesion on hospitals it has never seen? I pooled 5 public datasets from 5 countries (4,521 images) with patient- and duplicate-grouped splits, and built a near-duplicate audit that found 285 duplicate pairs, removing about 20% of BUSI as train–test leakage. In preliminary results, joint training gave no significant classification gain over strong single-task baselines on held-out hospitals. Code is private while the paper is in preparation.

**VAE clustering of hybrid-language music** · started as a solo CSE425 project, now extended with Moin Mostakim · [code](https://github.com/shimla50/VAE_Music_Clustering)
VAE and conditional VAE clustering of English and Bangla songs from lyrics, audio and genre, compared with PCA, autoencoder and raw-feature baselines.

### Projects

- [Joint pet segmentation and breed classification](https://github.com/shimla50/cse428-pet-unet): U-Net vs Attention U-Net with a shared encoder on Oxford-IIIT Pet (CSE428 Image Processing)
- [MediFind](https://github.com/RaiyanSafwan/MediFind): pharmacy locator and medicine availability system in Laravel and MySQL; I designed the database and built the map and route finder (CSE471, group project)
- [CheckInn](https://github.com/shimla50/CheckInn-A-Hotel-Management-System): MERN hotel management system with role-based access (CSE470)
- [MedResearchOps](https://github.com/shimla50/medresearchops-clinical-ai-platform): Next.js and FastAPI prototype of a medical-imaging AI research workflow (not a medical device)
- Systems coursework: [compiler front end](https://github.com/shimla50/cse420-compiler-labs) in Flex/Bison, [process manager simulator](https://github.com/shimla50/cse321-process-manager) with POSIX threads, [computer networks labs](https://github.com/shimla50/cse421-computer-networks-labs), [OrbitX network design](https://github.com/shimla50/orbitx-packet-tracer)

### Tools

Python, PyTorch, scikit-learn, segmentation-models-pytorch, open_clip, Hugging Face, TorchXRayVision, NumPy, pandas · C, JavaScript, PHP, SQL · Git, Linux, LaTeX

### Contact

[shimla50.github.io](https://shimla50.github.io) · shimlasnigdha@gmail.com · [LinkedIn](https://www.linkedin.com/in/shimla-aktar)
