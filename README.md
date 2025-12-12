# YouTube Auto-Upload                                                           
                                                                                
Automatically upload videos to YouTube from a local directory.                  
                                                                                
## Why this repo                                                                
                                                                                
This repository provides a simple, automated way to upload videos to YouTube    
from a local directory. It is designed for users who need to upload videos      
regularly and want to avoid the manual process of uploading through the YouTube 
web interface.                                                                  
                                                                                
## Background                                                                   
                                                                                
This solution fits situations where you have a directory of videos that you want
to upload to YouTube on a regular basis. It is particularly useful for content  
creators, educators, or businesses that need to upload videos frequently and    
want to streamline the process.                                                 
                                                                                
## Use Cases                                                                    
                                                                                
- Automatically upload videos from a local directory to YouTube.                
- Schedule regular uploads of videos.                                           
- Integrate video uploads into a larger workflow or pipeline.                   
                                                                                
## Quick Start                                                                  
                                                                                
1. Clone this repository.                                                       
2. Install the required dependencies using `pip install -r requirements.txt`.   
3. Configure your YouTube API credentials in the                                
`client_secret_51351923137-4e24fhrvromp18rmf4iuvc3hcid` file.                   
4. Place your videos in the directory specified by `VIDEO_PATH` in `main.py`.   
5. Run the script using `python main.py`.                                       
                                                                                
## Detailed Installation and Usage                                              
                                                                                
### Installation                                                                
                                                                                
1. Clone the repository:                                                        
   ```bash                                                                      
   git clone <repository-url>                                                   
   cd youtube-auto-upload                                                       
                                                                                

 2 Install the required dependencies:                                           
                                                                                
                                                                                

Usage                                                                           

 1 Configure your YouTube API credentials:                                      
    • Create a project in the Google Cloud Console.                             
    • Enable the YouTube Data API v3.                                           
    • Create a client ID and client secret.                                     
    • Save the client secret file as                                            
      client_secret_51351923137-4e24fhrvromp18rmf4iuvc3hcid in the root         
      directory of the project.                                                 
 2 Update the VIDEO_PATH in main.py to point to the directory containing your   
   videos:                                                                      
                                                                                
   VIDEO_PATH = "path/to/your/videos"                                           
                                                                                
 3 Run the script:                                                              
                                                                                
                                                                                


Development Progress                                                            

This repository is in its early stages. The basic functionality of uploading    
videos to YouTube is implemented, but there are several areas that need         
improvement and additional features that could be added.                        


What this Repository Not Yet Solved                                             

 • Error handling for various scenarios (e.g., network issues, invalid video    
   files).                                                                      
 • Support for different video formats and resolutions.                         
 • Advanced features like scheduling uploads, setting video metadata (title,    
   description, tags), and managing playlists.                                  
 • Comprehensive logging and monitoring.                                        


Contributing                                                                    

Contributions are welcome! Please feel free to submit issues, pull requests, or 
suggestions for improvements. Make sure to follow the existing code style and   
include tests for any new features.                                             


License                                                                         

This project is licensed under the Apache License 2.0. See the LICENSE file for 
details.                                                                        

