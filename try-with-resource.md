Before:
	`public static void writeZipFile(List<String> combinedList) {
		FileOutputStream file = null;
		Writer writer = null;
		GZIPOutputStream gzipOutputStream = null;
		try {
			file = new FileOutputStream(targetFileName);
			gzipOutputStream = new GZIPOutputStream(file);
			writer = new OutputStreamWriter(gzipOutputStream, "UTF-8");
			for (String log : combinedList) {
				writer.write(log+"\n");
			}
		} catch (IOException e) {
			System.err.println("Error writing the file : ");
			e.printStackTrace();
		} finally {
			if (writer != null && writer != null) {
				try {
					writer.close();
					gzipOutputStream.close();
					file.close();
				} catch (IOException e) {
					e.printStackTrace();
				}
			}
		}
	}`
After:
	`public static void writeZipFile(List<String> combinedList) {
		try (
				FileOutputStream file = new FileOutputStream(targetFileName);
				GZIPOutputStream gzipOutputStream = new GZIPOutputStream(file);
				Writer writer = new OutputStreamWriter(gzipOutputStream, "UTF-8")
		){
			for (String log : combinedList) {
				writer.write(log+"\n");
			}
		} catch (IOException e) {
			System.err.println("Error writing the file : ");
			e.printStackTrace();
		}
	}`