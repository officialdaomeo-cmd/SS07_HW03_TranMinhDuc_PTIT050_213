@Service
public class DocumentIngestionService {

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {

        // Đọc tài liệu Markdown
        MarkdownDocumentReader reader =
                new MarkdownDocumentReader(resource);

        List<Document> rawDocs = reader.read();

        // Chia nhỏ tài liệu với kích thước vừa phải
        // và có overlap để giữ ngữ cảnh giữa các chunk
        TokenTextSplitter splitter =
                new TokenTextSplitter(
                        500,   // chunkSize
                        100,   // overlap
                        1,
                        1000,
                        true
                );

        List<Document> splitDocs = splitter.apply(rawDocs);

        // Lưu các chunk vào Vector Store
        vectorStore.accept(splitDocs);
    }
}
