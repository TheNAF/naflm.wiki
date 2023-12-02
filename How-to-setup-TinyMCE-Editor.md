To configure TinyMCE Editor for your OBBLM site, just do the following steps.

1.  Navigate to: https://www.tiny.cloud/my-account/integrate/

2.  Go to the approved domains tab and enter your OBBLM Site's domain name.
![image](https://github.com/TheNAF/naflm/assets/5065918/54b14e96-5589-4f46-958c-53a19ab5e7a0)

3. Navigate to the JWT Keys page.  Here we will generate a new JSON Web Token Key for use on our site.
![image](https://github.com/TheNAF/naflm/assets/5065918/d0dcde04-1581-413c-bd5c-699344491c15)

4.  Enter a description of the key you're generating.  Then select the Key Length.  You have a choice of 2048 or 4096.  I personally used 2048, but you can choose which you want.

![image](https://github.com/TheNAF/naflm/assets/5065918/22c555ec-d3e3-4e27-81ae-8fb1219a7279)

5.  Once you've created the keypair, you must download it.  Note this is a ONE TIME option.  If you don't download it, you'll have to generate a new pair.
![image](https://github.com/TheNAF/naflm/assets/5065918/f9e6383d-a81a-4301-9aad-cc38d5b0d3b8)

6.  After you've downloaded your key, unpack the zipped package and open it in a file explorer.
![image](https://github.com/TheNAF/naflm/assets/5065918/78aa13d6-710e-44dd-880d-3720f3e50f95)

7. Open the "public.pkcs1.pem file in a text editor. Select Everything between the -----BEGIN RSA PUBLIC KEY----- and -----END RSA PUBLIC KEY----- tags and copy it to the clipboard.  Don't take a picture of this and put it online, because it's your private key! :)

8. In your OBBLM install, edit the file /lib/class_htmlout.php.  The text you want is around line 880 currently, but that can change as the code develops.  Do a search for "tiny" in the file and you'll find the section.  See the pic below for what you're looking for.
![image](https://github.com/TheNAF/naflm/assets/5065918/c16e2fc3-6d97-4c53-bacb-07146a99d86a)

9.  You need to paste in your key over the "placeholder key" in line 885.  Replace everything between the / marks.
![image](https://github.com/TheNAF/naflm/assets/5065918/f8b7896d-d94b-4446-aee7-551b9bac3030)

This is probably going to look weird in your editor, but don't worry, it'll work.

10.  Save the file, reload your OBBLM site.  If the MCE error went away, you did it right!  Congrats!
