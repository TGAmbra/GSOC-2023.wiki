## GSoC 2023 Final Report

## Project description
The current Keras Database [1] offers only four functional tutorials for 3D datasets, with the most recent one from the summer of 2021. To bridge this gap, I'm suggesting a fresh tutorial for this project inspired by a prominent 2022 paper on 3D shape reconstruction titled "Learning to Generate 3D Shapes from a Single Example" [2]. The paper introduces a model that generates new shapes from a single reference, opening an exciting avenue for further exploration in this field.

## Details
![Original paper results](https://www.google.com/imgres?imgurl=https%3A%2F%2Fuser-images.githubusercontent.com%2F32172140%2F182961115-c4d5aa26-b9c5-4f44-afda-28d0f785c6d3.jpg&tbnid=gHdYDzChNBfdzM&vet=12ahUKEwiY0LDOhvaAAxWH-qQKHQCXDwEQMygAegQIARBQ..i&imgrefurl=https%3A%2F%2Fgithub.com%2FChrisWu1997%2FSingleShapeGen&docid=vgXQ11L3yzP2FM&w=2470&h=690&q=Learning%20to%20Generate%203D%20Shapes%20from%20a%20Single%20Example&ved=2ahUKEwiY0LDOhvaAAxWH-qQKHQCXDwEQMygAegQIARBQ)
The original model comprises a sequence of generators {𝐺𝑖 } and discriminators {𝐷𝑖 }, trained using a voxel pyramid {𝑥𝑖 } of a single reference shape. Training progresses gradually, from the coarsest to the finest scale. Our project will directly use voxels as training instead of using a voxel pyramid. Shape generation begins with random 3D noise 𝑍0 of the same dimensions as the voxel grid 𝑥0. The noise 𝑍0 is projected by network 𝑃 onto the three feature planes to obtain the initial tri-plane feature map 𝑃 (𝑍0), which is then input to the first generator 𝐺0. Each subsequent generator 𝐺𝑖 at level 𝑖 produces a tri-plane map 𝑇𝑖, which is upsampled and serves as input for the next level. During training of the 𝑖-th level discriminator 𝐷𝑖, the output tri-plane feature map 𝑇𝑖 is decoded by MLP decoder 𝑀𝑖 to generate shape 𝑥˜𝑖 (in voxelized form). 𝐷𝑖 aims to distinguish patches in 𝑥˜𝑖 from their corresponding patches in 𝑥𝑖.

## Key Deliverables
The tutorial is presented in a Colab Notebook and includes various blocks with instructions for each step:
- **Setup**: Downloads and checks necessary libraries, ensuring appropriate versions and imports.
- **Load data**: Uses a 3D free model, a [small elm tree](https://www.cgtrader.com/free-3d-models/plant/other/low-poly-elm-tree-for-free-3d-model) in OBJ format. It loads and visualizes the 3D object.
- **Data processing**: Normalizes the object within a unit sphere and converts it to a[Binvox file format](https://github.com/ShashwatNigam99/MeshToBinvox.git), then loads it as a numpy array.
- **Projection model**: Takes a Gaussian noise tensor as input and produces three feature maps.
- **Generator O and Generator N**: These two generators have distinct structures, with 𝑮_𝑁 incorporating up-sampling and skip-add connections. Both take the feature maps and apply transformations.
- **MLP**: Generates a new shape and outputs the occupancy value of the new shape from the input feature maps.
- **Reconstruction of generated shapes**: Reconstructs a volume from the generated feature maps and voxels.
- **Discriminator**: Inputs the training shape and outputs a score map.
- **Training Loop**: Sets hyperparameters, calculates losses for generators and discriminators, and plots loss variations across epochs.

## Future directions
In the future, the inclusion of voxel pyramid features and evaluating performance differences is a possibility. This addition could enable the generation of shapes with higher resolution (as in the original paper). Currently, our model focuses on generating shapes of the same resolution as the input.

## Challenges
Throughout this journey, I encountered various challenges that, in hindsight, transformed into opportunities for growth. One of the most significant challenges was effective time management. Unfortunately, I faced a period of illness that required hospitalization, forcing me to take a break. However, I remained resolute, maintaining a positive outlook and returning to the project with renewed vigor after my recovery.

Another challenge was distilling the extensive content of the paper into a concise and comprehensive tutorial. [The original code repository](https://github.com/ChrisWu1997/SingleShapeGen/tree/7b9afb041889ed49f1a53481e0262ba7d79d8963),written in PyTorch, posed a unique challenge in adapting it to Keras. This process required careful consideration of what elements were essential to retain and how best to implement them in the Keras framework.

## Learnings
The learning curve throughout this project was steep, but it was also incredibly rewarding. Embracing challenges and working through them not only improved my technical skills but also strengthened my resilience. The insights gained into generative models, Keras API (specifically difference between Sequential and functional), and 3D data models have equipped me with valuable expertise that I'm eager to apply in future projects.  

I am deeply grateful for the opportunity to work with my mentor Shilpa Kancharla throughout this project. Her guidance and trust in my abilities allowed me the freedom to explore and experiment, which greatly enriched my learning experience. During a period of illness, her unwavering support played a significant role in my recovery and continued progress.

Furthermore, I reached out to the original authors of the paper for specific inquiries, and I am immensely appreciative of Mr. Rundi Wu's generous assistance. His insights provided valuable clarity and a deeper understanding of the subject matter. 

In sum, the collaborative spirit and mentorship I've received have played an instrumental role in my growth and progress. I approach these experiences with humility, acknowledging the generosity of those who have supported and guided me along this transformative path.

## Bibliography
[1] Team, K. Keras documentation: Code examples, Keras. Available at:
https://keras.io/examples/ (Accessed: August 24, 2023).
[2] Wu, R. and Zheng, C., 2022. Learning to generate 3d shapes from a single example. arXiv
preprint arXiv:2208.02946.

