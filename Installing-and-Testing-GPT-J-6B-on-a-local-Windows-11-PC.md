***
**What PC Hardware are you installing this on?**
***
CPU: AMD Ryzen Threadripper 1920X 12-Core Processor<br />
RAM: 64GB DDR4 - Quad Channel<br />
Storage: 1TB NVME<br />
GPU: Gigabyte 2080TI (11GB VRAM)<br />
***
**Is your hardware good enough to run this well?**
***
No, I would need a GPU with about 24GB of VRAM to be able to hold the model in GPU memory and utilize the GPU, so I'm going to have to use CPU instead. :-(
***
**What installation steps did you perform?**
***
1. Download and install Python 3.10 from https://www.python.org/downloads/windows/
2. Download PIP installer - https://bootstrap.pypa.io/get-pip.py  
3. From a CMD run python get-pip.py  
4. Go to https://pytorch.org/get-started/locally/ and select the appropriate setup you want in order to install the correct PyTorch elements.

In my case, I’m choosing the following.

PyTorch Build: Windows<br />
Your OS: Windows<br />
Package: Pip<br />
Language: Python<br />
Compute Platform: CPU<br />

Run this Command: `pip3 install torch torchvision torchaudio`

[What is torch, torchvision and tochaudio?](https://github.com/Promootheus/Beginner-AI-Knowledgebase/wiki/Torch,-torchvision-and-torchaudio)

Due to the VRAM limitation of my 2080Ti being 11GB, I’m opting for the CPU version because 11GB isn’t enough space to hold the 16bit or 32bit float version of the model in VRAM, although I do have 64GB System RAM and a Threadripper 1920x so I may be able to scrape by, though I expect it to be much slower than if I were using GPU (someone has guesstimated that it will be about 5% as fast).

5. Install Transformers with <br />
`pip install transformers`

6. Enter python from the command line

7. Within Python enter

`from transformers import pipeline`

8. Setup the generator<br />

`generator = pipeline(‘text-generation’, model=‘EleutherAI/gpt-j-6b-Float16’)`<br />
(This will download the pretrained model)

9. Create a new variable called prompt<br />

`prompt = “How did Bucky Barnes and Natasha Romanoff meet in the comics?”`<br />

`res = generator(prompt, max_length=100, do_sample=True, temperature=0.1)`

10. Type in `res` to see the value

11. Save the cached copy to another drive dedicated to storing the models.<br />

`generator.save_pretrained(“D:\AI\pipelines\gpt-neox-20b”)`

12. The next time I want to access the model I can do the following <br />
Open a command prompt<br />
Type in `python` to to enter python.<br />
Enter the following line by line<br />
`from transformers import pipeline`<br />
`generator = pipeline(‘text-generation’, model = “D:\AI\pipelines\gpt-j-6b-Float16”)`<br />
`prompt = “How did Bucky Barnes and Natasha Romanoff meet in the comics?”`<br /><br />
`res = generator(prompt, max_length=100, do_sample=True, temperature=0.1)`

***
How was performance?
***
Using the gpt-j-6b-main...<br />
RAM Usage: 23.363GB<br />
CPU Usage: 54%<br />
Time to generate response: 2m30s<br />
***
Output of res?
***
`>>> res`<br />
`[{'generated_text': 'How did Bucky Barnes and Natasha Romanoff meet in the comics?\n\nNatasha Romanoff is a Russian spy who was trained by the KGB. She is a highly skilled assassin and a master of martial arts. She is also a highly skilled spy. She is a member of the Avengers and the X-Men. She is also a member of the Avengers and the X-Men. She is also a member of the Avengers and the X-Men. She is also a member of the'}]`
***
Any issues?
***
No, but I did get a warning. Looks like I was using an out of date method that will soon be removed.<br />

`py:1186: UserWarning: You have modified the pretrained model configuration to control generation. This is a deprecated strategy to control generation and will be removed soon, in a future version. Please use a generation configuration file (see https://huggingface.co/docs/transformers/main_classes/text_generation)`






