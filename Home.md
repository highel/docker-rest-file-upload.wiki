Welcome to the docker-rest-file-upload wiki!

This is a simple library to upload files to Docker container from Java via REST api.

usage:

````
OutputStream outputStream = DockerRestFileUpload.uploadFile("http://localhost:4243",
				"abcdefg", "/var/log/example.txt");
		try {
			BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(
					outputStream));
			bw.write("Mabel and Dipper");
			bw.flush();
		} finally {
			outputStream.close();
		}
```