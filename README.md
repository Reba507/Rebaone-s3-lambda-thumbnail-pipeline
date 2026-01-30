# Rebaone-s3-lambda-thumbnail-pipeline
This project implements an event-driven serverless architecture using AWS services to automatically generate 200×200 pixel thumbnails for any image uploaded to an Amazon S3 source bucket

# Architecture
The flow is event-driven: S3 upload triggers Lambda, which reads the image, processes it, and writes the thumbnail.
<img width="802" height="533" alt="diagram drawio" src="https://github.com/user-attachments/assets/1e17b13a-4b3e-422e-aa8a-10576fc93973" />

High-Level Flow

Upload: User uploads an image to source S3 bucket.
Trigger: S3 event notification invokes Lambda function.
Process: Lambda downloads the image, resizes it to fit 200×200 using Pillow, and uploads thumbnails to processed bucket.
Output: Thumbnail is ready for use

AWS Screenshots
# 1. S3 Buckets
<img width="1600" height="824" alt="s3-buckets" src="https://github.com/user-attachments/assets/cd76338e-dd85-4adc-ac21-215a92b634b0" />

# 2. Source Bucket – Uploaded Image
Source Bucket with uploaded file
<img width="1595" height="744" alt="image" src="https://github.com/user-attachments/assets/85918da8-a9ee-4b7e-abc9-d95a86e2e48c" />

# 3. Event Notification (Trigger)
S3 Event Notification to Lambda
<img width="1592" height="766" alt="Trigger" src="https://github.com/user-attachments/assets/9dba84a7-38a0-4462-a6d0-93a738e2982c" />

# 4. Lambda Function – Code & Layer
Lambda Code tab with Pillow layer
<img width="1600" height="793" alt="Lambda-function" src="https://github.com/user-attachments/assets/84715373-0a93-4d51-a885-6e29795d71ad" />


# 6. Lambda Runtime Settings
Runtime: Python 3.12 + x86_64
<img width="1041" height="132" alt="image" src="https://github.com/user-attachments/assets/93594f80-2457-4aec-8f08-0a4544db0374" />


# 7. Lambda Test Execution (Success)
Result – thumbnail created
<img width="1600" height="744" alt="thumbnail-generator test" src="https://github.com/user-attachments/assets/02b6513e-828f-44b7-b6ab-fc1cfbce2c79" />


# 8. Processed Bucket – Generated Thumbnail
Processed bucket 
<img width="1600" height="826" alt="Image-processed" src="https://github.com/user-attachments/assets/c877d988-8806-488e-9de6-a12ba3eff5ab" />


# 9. Thumbnail Preview (Resized Image)
Thumbnail image – 200×200
<img width="1590" height="864" alt="200x200 resized" src="https://github.com/user-attachments/assets/5a5697d1-1ee0-457f-bd8c-7d1bcdb4e8b6" />


# 10. IAM Role & Policy
IAM role 
<img width="1600" height="771" alt="IAM permissions" src="https://github.com/user-attachments/assets/508eae93-8195-49e1-89ad-0aab66ea1c32" />



