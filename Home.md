# **FACE RECOGNITION HUAWEI**


This code is written in Python language using the services de Huawei Cloud , more specific Face recognition service. The IDE used was Visual Studio 2017 but you can use other (Huawei_face_recognition.py is the main file)

the important variables

    main image with a face of the person
    path_base_image=""
    
    sample image take for any camera
    path_sample_image=""

 
    Endpoint for autentication
    API_ENDPOINT_AUTH = "https://iam.ap-southeast-1.myhuaweicloud.com/v3/auth/tokens"
    
    Endpoint of the project
    API_ENDPOINT_FR = "https://face.ap-southeast-1.myhuaweicloud.com/v2/061618654d800fc02f6ac00fdca63540/face-compare"

the program run with a sleep of 3 second for wait a camera get sample image , using this asynchronous method the script is independent of the camera