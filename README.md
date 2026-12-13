# Advanced RAG System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-4B5563?style=flat-square)

Bir banka için, müşteri sorularını banka belgelerinden yanıtlayan RAG tabanlı bir dijital asistan. VakıfBank **Hack to the Future 2024**'te 250'den fazla takım arasından finale kalan 14 takımdan birinin projesidir.

Asistan, her soruyu önce doğru kaynağa yönlendirir. Ardından bulunan belgelerin soruyla ilgili olup olmadığını ve üretilen cevabın belgelere dayanıp dayanmadığını ayrı ayrı denetler. Cevap belgelere dayanmıyorsa yeniden üretir. Soruyu yanıtlayamıyorsa kullanıcıyı müşteri hizmetlerine yönlendirir.

## Nasıl çalışıyor

```mermaid
flowchart LR
    Q([Soru]) --> R{Yönlendirici}
    R -->|banka bilgisi| RET[Belge getir]
    R -->|müşteri hizmetleri| CS[Müşteri hizmetleri]
    RET --> GD{Belgeler ilgili mi?}
    GD -->|evet| GEN[Cevap üret]
    GD -->|hayır| CS
    CS --> GEN
    GEN --> H{Belgelere dayanıyor mu?}
    H -->|hayır| GEN
    H -->|evet| A{Soruyu yanıtlıyor mu?}
    A -->|evet| END([Cevap])
    A -->|hayır| CS
```

Her karar adımı (`graph/chains/`) ayrı bir LLM zinciridir: yönlendirici, belge değerlendirici, halüsinasyon denetleyici ve cevap değerlendirici.

## Kurulum

```bash
git clone https://github.com/fillopisyu/AdvancedRagSystem.git
cd AdvancedRagSystem
pip install -r requirements.txt
```

Proje klasöründe bir `.env` dosyası oluşturun:

```
OPENAI_API_KEY=
LANGCHAIN_API_KEY=
LANGCHAIN_TRACING_V2=
LANGCHAIN_PROJECT=
TAVILY_API_KEY=
```

## Çalıştırma

1. Banka bilgilerini içeren belge repoda yoktur. `ingestion.py` içindeki belge yolunu kendi `.docx` dosyanızla değiştirip vektör veritabanını oluşturun:

   ```bash
   python ingestion.py
   ```

2. Asistanı başlatın ve sorularınızı yazın (çıkmak için `q`):

   ```bash
   python main.py
   ```

## Proje yapısı

```
main.py            # Komut satırı arayüzü
ingestion.py       # Belgeleri parçalayıp ChromaDB'ye yükler
graph/graph.py     # LangGraph iş akışı
graph/chains/      # Yönlendirici ve değerlendirici zincirler
graph/nodes/       # Getirme, değerlendirme, üretme ve müşteri hizmetleri adımları
```
