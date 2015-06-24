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

Upload is implemented via docker exec and exec/start commands. This library basically emulates
```docker exec -i ubuntu /bin/bash -c 'cat > file' < file``` behaviour, so it requires `bash` and `cat` to be available inside container.

Based on the HttpHijack class by Nick (missedone) Tan: https://gist.github.com/missedone/76517e618486db746056
and answer on StackOverlow http://stackoverflow.com/a/24167546/241986